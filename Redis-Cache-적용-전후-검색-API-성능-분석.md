## 1. 테스트 목적

검색 API에 Redis Cache를 적용했을 때 다음을 확인하기 위해 성능 테스트를 수행했다.

- 평균 응답 시간이 얼마나 줄어드는지
- 얼마나 더 많은 요청을 감당할 수 있는지
- 고부하 상황에서 포화 지점(Saturation Point)이 어떻게 달라지는지

비교 대상은 다음과 같다.

- v1: 캐시 미적용 검색 API
- v2: Redis Remote Cache 적용 검색 API

---

## 2. 테스트 대상

- `GET /api/v1/products?keyword=스타벅스&amp;page=0&amp;size=10`
- `GET /api/v2/products?keyword=스타벅스&amp;page=0&amp;size=10`

---

## 3. 테스트 환경

- 애플리케이션: Spring Boot 4
- DB: MySQL
- Cache: Redis Remote Cache
- 더미 데이터: 검색 대상 테이블 50,000건 이상 적재
- 부하 테스트 도구: k6 `v2.0.0-rc1`
- 테스트 키워드: `스타벅스`

---

## 4. 사전 확인: 포스트맨 호출 비교

동일한 검색 조건으로 3회 호출해 캐시 효과를 먼저 확인했다.

| 구분 | API | 1차 호출 | 2차 호출 | 3차 호출 | 검색 SQL 실행 여부 | 비고 |
| --- | --- | --- | --- | --- | --- | --- |
| v1 | `/api/v1/products?keyword=스타벅스&amp;page=0&amp;size=10` | 652ms | 90ms | 89ms | 매번 실행 | 캐시 미적용 |
| v2 | `/api/v2/products?keyword=스타벅스&amp;page=0&amp;size=10` | 123ms | 41ms | 10ms | 1차만 실행 | Redis cache hit |

해석:

- v1은 매 요청마다 검색 SQL이 수행되었다.
- v2는 최초 1회 조회 이후 캐시가 재사용되면서 응답 시간이 빠르게 감소했다.

---

## 5. 부하 테스트 시나리오

k6의 `stages` 옵션을 사용해 가상 사용자 수를 점진적으로 증가시키는 Ramp-up 방식으로 테스트를 수행했다.

### 5-1. 1차 시나리오

- 30초 동안 10 VU까지 증가
- 1분 동안 30 VU까지 증가
- 1분 동안 50 VU까지 증가
- 30초 동안 0 VU까지 감소

```js
stages: [
  { duration: '30s', target: 10 },
  { duration: '1m', target: 30 },
  { duration: '1m', target: 50 },
  { duration: '30s', target: 0 },
```
<html>
<body>
<!--StartFragment--><h3>5-2. 2차 고부하 시나리오</h3>
<ul>
<li>최대 150 VU</li>
<li>30초 → 30 VU</li>
<li>1분 → 80 VU</li>
<li>1분 → 120 VU</li>
<li>1분 → 150 VU</li>
<li>30초 → 종료</li>
</ul>
<h3>5-3. Ramp-up을 사용한 이유</h3>
<ul>
<li>실제 서비스 트래픽은 한순간에 고정된 수치로 들어오기보다 점진적으로 증가하는 경우가 많다.</li>
<li>부하를 단계적으로 올려야 어느 지점에서 성능 저하가 발생하는지 확인하기 쉽다.</li>
<li>포화 지점(Saturation Point)을 확인할 때 더 자연스러운 부하 패턴을 재현할 수 있다.</li>
</ul>
<hr>
<h2>6. 테스트 기준(threshold)</h2>
<pre><code>thresholds: {
  http_req_failed: ['rate&lt;0.01'],
  http_req_duration: ['p(95)&lt;1000'],
  checks: ['rate&gt;0.99'],
}
</code></pre>
<p>의미는 다음과 같다.</p>
<ul>
<li>실패율 1% 미만</li>
<li>p95 응답 시간 1초 미만</li>
<li>체크 성공률 99% 이상</li>
</ul>
<p>이 기준을 둠으로써 단순 실행이 아니라 명확한 품질 기준 하에서 테스트했다는 점을 설명할 수 있다.</p>
<hr>
<h2>7. 측정 지표</h2>
<ul>
<li>평균 응답 시간(avg)</li>
<li>p95 응답 시간</li>
<li>실패율(http_req_failed)</li>
<li>처리량(req/s)</li>
<li>총 요청 수</li>
</ul>
<p>TPS는 아래 기준으로 해석했다.</p>
<pre><code>TPS ≈ 총 요청 수 / 총 테스트 시간(초)
</code></pre>
<p>예시:</p>
<pre><code>총 요청 9000건, 총 테스트 시간 180초라면 TPS = 50 req/s
</code></pre>
<hr>
<h2>8. 1차 기본 부하 테스트 결과 (최대 50 VU)</h2>

구분 | avg 응답 시간 | p95 | 실패율 | 총 요청 수 | 처리량(req/s)
-- | -- | -- | -- | -- | --
v1 | 114.8ms | 161.76ms | 0.00% | 4017 | 22.197403
v2 1차 | 3.15ms | 3.73ms | 0.00% | 4463 | 24.673329
v2 2차 | 3.13ms | 3.8ms | 0.00% | 4462 | 24.680427

<!--StartFragment--><h3>8-1. 평균 응답 시간 비교</h3>
<ul>
<li>v1 평균 응답 시간: <code>114.8ms</code></li>
<li>v2 1차 평균 응답 시간: <code>3.15ms</code></li>
<li>v2 2차 평균 응답 시간: <code>3.13ms</code></li>
</ul>
<p>개선율은 다음과 같다.</p>
<ul>
<li>v1 → v2 1차: <code>(114.8 - 3.15) / 114.8 × 100 ≈ 97.26%</code></li>
<li>v1 → v2 2차: <code>(114.8 - 3.13) / 114.8 × 100 ≈ 97.27%</code></li>
</ul>
<p>즉, Redis Cache 적용 후 평균 응답 시간이 약 97% 감소했다.</p>
<h3>8-2. p95 비교</h3>
<ul>
<li>v1 p95: <code>161.76ms</code></li>
<li>v2 1차 p95: <code>3.73ms</code></li>
<li>v2 2차 p95: <code>3.8ms</code></li>
</ul>
<p>개선율은 다음과 같다.</p>
<ul>
<li>v1 → v2 1차: <code>(161.76 - 3.73) / 161.76 × 100 ≈ 97.69%</code></li>
<li>v1 → v2 2차: <code>(161.76 - 3.8) / 161.76 × 100 ≈ 97.65%</code></li>
</ul>
<p>즉, 상위 95% 요청 기준 응답 시간도 약 97% 이상 개선되었다.</p>
<h3>8-3. 처리량 비교</h3>
<ul>
<li>v1 처리량: <code>22.197403 req/s</code></li>
<li>v2 1차 처리량: <code>24.673329 req/s</code></li>
<li>v2 2차 처리량: <code>24.680427 req/s</code></li>
</ul>
<p>증가율은 다음과 같다.</p>
<ul>
<li>v1 → v2 1차: <code>(24.673329 - 22.197403) / 22.197403 × 100 ≈ 11.15%</code></li>
<li>v1 → v2 2차: <code>(24.680427 - 22.197403) / 22.197403 × 100 ≈ 11.18%</code></li>
</ul>
<p>즉, 동일한 부하 시나리오에서 처리량은 약 11% 증가했다.</p>
<h3>8-4. 실패율 비교</h3>
<ul>
<li>v1 실패율: <code>0.00%</code></li>
<li>v2 1차 실패율: <code>0.00%</code></li>
<li>v2 2차 실패율: <code>0.00%</code></li>
</ul>
<p>즉, 1차 테스트 범위에서는 모든 구간이 안정적으로 동작했다.</p>
<h3>8-5. 1차 테스트 해석</h3>
<ul>
<li>v1 대비 v2는 평균 응답 시간이 약 97% 감소했다.</li>
<li>p95 역시 약 97% 이상 감소했다.</li>
<li>처리량은 약 11% 증가했다.</li>
<li>최대 50 VU 구간에서는 실패율 없이 안정적으로 처리했다.</li>
</ul>
<h3>8-6. 1차 테스트 한계</h3>
<ul>
<li>v1도 실패하지 않았고</li>
<li>threshold를 만족했으며</li>
<li>명확한 병목이나 포화 지점이 관찰되지 않았다.</li>
</ul>
<p>따라서 Redis Cache가 시스템 한계를 얼마나 뒤로 미루는지 확인하기 위해 더 높은 부하 테스트가 필요하다고 판단했다.</p>
<hr>
<h2>9. 2차 고부하 테스트 결과 (최대 150 VU)</h2>

구분 | avg 응답 시간 | p95 | 실패율 | 총 요청 수 | 처리량(req/s)
-- | -- | -- | -- | -- | --
v1 고부하 | 786.16ms | 1.55s | 0.00% | 11280 | 46.885874
v2 고부하(warm) | 2.92ms | 3.76ms | 0.00% | 20036 | 83.187599

<!--StartFragment--><h3>9-1. 평균 응답 시간 비교</h3>
<ul>
<li>v1 고부하 avg: <code>786.16ms</code></li>
<li>v2 고부하 avg: <code>2.92ms</code></li>
</ul>
<p>개선율:</p>
<ul>
<li><code>(786.16 - 2.92) / 786.16 × 100 ≈ 99.63%</code></li>
</ul>
<p>즉, 고부하 구간에서 평균 응답 시간은 약 99.6% 감소했다.</p>
<h3>9-2. p95 비교</h3>
<ul>
<li>v1 고부하 p95: <code>1.55s</code></li>
<li>v2 고부하 p95: <code>3.76ms</code></li>
</ul>
<p>개선율:</p>
<ul>
<li><code>1.55s = 1550ms</code></li>
<li><code>(1550 - 3.76) / 1550 × 100 ≈ 99.76%</code></li>
</ul>
<p>즉, 상위 95% 요청 기준 응답 시간은 약 99.8% 개선되었다.</p>
<h3>9-3. 처리량 비교</h3>
<ul>
<li>v1 고부하 처리량: <code>46.885874 req/s</code></li>
<li>v2 고부하 처리량: <code>83.187599 req/s</code></li>
</ul>
<p>증가율:</p>
<ul>
<li><code>(83.187599 - 46.885874) / 46.885874 × 100 ≈ 77.43%</code></li>
</ul>
<p>즉, 고부하 구간에서는 처리량이 약 77% 증가했다.</p>
<hr>
<h2>10. v2 1차와 v2 2차 비교 해석</h2>

구분 | avg | p95 | req/s
-- | -- | -- | --
v2 1차 | 3.15ms | 3.73ms | 24.673329
v2 2차 | 3.13ms | 3.8ms | 24.680427


<p>이 결과는 다음을 의미한다.</p>
<ul>
<li>Redis Cache가 한 번 채워진 뒤에는 매우 안정적인 응답 성능을 유지한다.</li>
<li>1차 실행 시에도 전체 부하 구간 동안 대부분의 요청은 cache hit로 처리되었을 가능성이 높다.</li>
<li>이번 측정의 핵심 차이는 “캐시 없음 vs 캐시 있음”의 차이로 해석하는 것이 적절하다.</li>
</ul>
<!-- notionvc: 4f2c3b59-a32b-4e1c-b636-9317c6812d8e --><!--EndFragment-->
</body>
</html>
</ul>
<hr>
<h2>11. 포화 지점(Saturation Point) 분석</h2>
<h3>11-1. 포화 지점 판단 기준</h3>
<p>포화 지점은 보통 다음과 같은 신호로 판단할 수 있다.</p>
<ul>
<li>VU를 올렸는데 TPS가 더 이상 잘 증가하지 않음</li>
<li>p95가 갑자기 크게 증가함</li>
<li>실패율이 증가함</li>
<li>타임아웃 또는 에러가 발생함</li>
</ul>
<h3>11-2. 1차 테스트 기준</h3>
<p>최대 50 VU까지의 1차 테스트에서는 다음과 같은 결과를 확인했다.</p>
<ul>
<li>v1, v2 모두 실패율이 0%</li>
<li>threshold 충족</li>
<li>시스템이 안정적으로 동작</li>
</ul>
<p>따라서 1차 테스트만으로는 명확한 포화 지점에 도달했다고 보기 어려웠다.</p>
<p>즉, 1차 테스트는 기본 성능 차이를 확인하는 데는 충분했지만 시스템 한계 구간을 찾기에는 부하가 부족했다.</p>
<h3>11-3. 2차 테스트 기준 - v1</h3>
<p>v1은 최대 50 VU 구간에서는 큰 문제 없이 동작했지만, 150 VU까지 부하를 올리자 응답 시간이 급격히 증가했다.</p>
<ul>
<li>기본 부하 avg: <code>114.8ms</code></li>
<li>고부하 avg: <code>786.16ms</code></li>
<li>기본 부하 p95: <code>161.76ms</code></li>
<li>고부하 p95: <code>1.55s</code></li>
</ul>
<p>즉,</p>
<ul>
<li>실패는 발생하지 않았지만</li>
<li>응답 지연이 크게 증가했고</li>
<li>p95가 초 단위까지 상승했다</li>
</ul>
<p>따라서 v1은 고부하 구간에서 포화에 가까워지는 징후가 나타난다고 볼 수 있다.</p>
<h3>11-4. 2차 테스트 기준 - v2</h3>
<p>v2는 warm cache 상태에서 150 VU까지 부하를 올려도 성능이 거의 흔들리지 않았다.</p>
<ul>
<li>avg: <code>2.92ms</code></li>
<li>p95: <code>3.76ms</code></li>
<li>실패율: <code>0.00%</code></li>
<li>처리량: <code>83.19 req/s</code></li>
</ul>
<p>즉, 현재 테스트 범위에서는 v2의 명확한 포화 지점이 관찰되지 않았다.</p>
<h3>11-5. 최종 해석</h3>
<ul>
<li>1차 테스트에서는 포화 지점을 확인하지 못해 부하를 확대해 다시 측정했다.</li>
<li>2차 고부하 테스트 결과, v1은 응답 시간이 크게 증가하며 포화에 가까운 징후를 보였다.</li>
<li>반면 v2는 같은 조건에서도 매우 안정적인 응답 속도와 높은 처리량을 유지했다.</li>
</ul>
<p>따라서 포화 지점은 캐시 미적용 v1이 훨씬 더 빨리 도달하며, Redis Cache 적용 v2는 훨씬 더 높은 부하까지 감당할 수 있다고 해석할 수 있다.</p>
<hr>
<h2>12. 결론</h2>
<p>이번 k6 부하 테스트를 통해 다음을 확인했다.</p>
<ol>
<li>캐시 미적용 v1 대비 Redis Cache가 적용된 v2는 응답 시간이 매우 크게 개선되었다.</li>
<li>평균 응답 시간은 약 97% 감소했다.</li>
<li>p95 응답 시간도 약 97% 이상 감소했다.</li>
<li>처리량은 약 11% 증가했다.</li>
<li>동일 부하 구간에서 실패율은 모두 0%로 안정적이었다.</li>
<li>고부하 구간에서는 처리량이 약 77% 증가했고, 응답 시간 개선 효과는 더욱 두드러졌다.</li>
<li>현재 테스트 범위에서는 v2의 명확한 포화 지점이 관찰되지 않았다.</li>
</ol>
<p>최종적으로, 읽기 비중이 높고 동일 검색 조건 재요청이 많은 검색 API에서는 Redis Cache 적용 효과가 매우 크다.</p>
<p>또한 Redis Cache는 단순히 응답 속도를 빠르게 하는 수준을 넘어, 시스템이 감당할 수 있는 부하 한계를 뒤로 미루는 데에도 큰 효과가 있다.</p>
<hr>
<h2>13. 향후 개선 및 추가 실험 방향</h2>
<p>이번 테스트로 캐시 적용 효과는 충분히 확인했지만, 운영 관점에서 더 신뢰도 높은 결론을 얻기 위해서는 아래 추가 실험이 유의미하다.</p>
<h3>13-1. 더 높은 VU 구간 확장 테스트</h3>
<p>현재 테스트는 최대 150 VU까지 진행되었기 때문에, v2의 실제 포화 지점을 확인하려면 더 높은 구간 테스트가 필요하다.</p>
<p>추천 시나리오:</p>
<ul>
<li>150 → 200 → 300 VU</li>
<li>200 → 400 → 600 VU</li>
<li>일정 VU를 장시간 유지하는 soak test</li>
</ul>
<p>이 테스트를 통해 다음을 확인할 수 있다.</p>
<ul>
<li>v2가 실제로 어느 지점에서 응답 시간이 흔들리는지</li>
<li>처리량 증가가 언제 둔화되는지</li>
<li>실패율이 언제부터 발생하는지</li>
</ul>
<h3>13-2. 캐시 만료 정책(TTL) 영향 분석</h3>
<p>현재 테스트는 warm cache 상태에서 매우 좋은 결과를 보였기 때문에, 실제 운영에서는 TTL 정책에 따른 성능 변화를 함께 보는 것이 좋다.</p>
<p>추가로 확인할 항목:</p>
<ul>
<li>TTL이 짧을 때 cache miss 증가 여부</li>
<li>인기 검색어와 비인기 검색어 간 성능 차이</li>
<li>캐시 갱신 시점에 순간 부하가 몰리는지 여부</li>
</ul>
<h3>13-3. 키워드 분산 테스트</h3>
<p>현재는 <code>스타벅스</code> 단일 키워드 중심 테스트이므로, 실제 서비스와 더 유사하게 만들려면 다양한 키워드 분포를 반영한 테스트가 필요하다.</p>
<p>예시:</p>
<ul>
<li>상위 인기 검색어 반복 요청</li>
<li>랜덤 키워드 요청</li>
<li>존재하지 않는 키워드 요청</li>
<li>페이지 번호와 size를 다양화한 요청</li>
</ul>
<p>이렇게 해야 캐시 hit 비율 변화까지 포함해 더 현실적인 분석이 가능하다.</p>
<h3>13-4. DB 및 Redis 자원 사용량 함께 측정</h3>
<p>응답 시간만 보는 것보다 인프라 사용량까지 함께 측정하면 캐시의 효과를 더 명확히 설명할 수 있다.</p>
<p>권장 관찰 지표:</p>
<ul>
<li>DB CPU 사용률</li>
<li>DB connection 사용량</li>
<li>Redis 메모리 사용량</li>
<li>Redis hit/miss ratio</li>
<li>애플리케이션 CPU, Heap, GC 지표</li>
</ul>
<p>이 데이터가 있으면 “빨라졌다”를 넘어 “어떤 자원이 얼마나 절감되었는지”까지 설명할 수 있다.</p>
<h3>13-5. 장애 대응 관점 테스트</h3>
<p>운영 환경에서는 Redis 장애 또는 네트워크 지연 상황도 고려해야 한다.</p>
<p>추가 테스트 예시:</p>
<ul>
<li>Redis unavailable 상황에서 fallback 동작 확인</li>
<li>Redis 지연 증가 시 응답 시간 변화 측정</li>
<li>캐시 장애 시 DB로 트래픽이 몰릴 때 시스템 안정성 확인</li>
</ul>
<p>이 테스트는 운영 안정성을 설명할 때 큰 도움이 된다.</p>
<hr>
<!--StartFragment--><h2>14. 그래프</h2>
<h3>평균 응답 시간 비교</h3>
<img width="359" height="260" alt="image" src="https://github.com/user-attachments/assets/545d0cfe-494e-4a7d-b23d-a7f32af6dff2" />


<pre><code class="language-mermaid">xychart-beta
    title &quot;평균 응답 시간 비교&quot;
    x-axis [&quot;v1 기본&quot;, &quot;v2 기본&quot;, &quot;v1 고부하&quot;, &quot;v2 고부하&quot;]
    y-axis &quot;ms&quot; 0 --&gt; 820
    bar [114.8, 3.13, 786.16, 2.92]
</code></pre>
<h3>p95 응답 시간 비교</h3>
<img width="363" height="259" alt="image" src="https://github.com/user-attachments/assets/fbddd566-9e64-4f0e-bf96-0877ef38f776" />


<pre><code class="language-mermaid">xychart-beta
    title &quot;p95 응답 시간 비교&quot;
    x-axis [&quot;v1 기본&quot;, &quot;v2 기본&quot;, &quot;v1 고부하&quot;, &quot;v2 고부하&quot;]
    y-axis &quot;ms&quot; 0 --&gt; 1600
    bar [161.76, 3.73, 1550, 3.76]
</code></pre>
<h3>처리량 비교</h3>
<img width="362" height="251" alt="image" src="https://github.com/user-attachments/assets/8260d955-0c3a-4c4f-b4da-ffe3ba481fbe" />

<pre><code class="language-mermaid">xychart-beta
    title &quot;처리량 비교&quot;
    x-axis [&quot;v1 기본&quot;, &quot;v2 기본&quot;, &quot;v1 고부하&quot;, &quot;v2 고부하&quot;]
    y-axis &quot;req/s&quot; 0 --&gt; 90
    bar [22.20, 24.68, 46.89, 83.19]
</code></pre>
<h3>요약 표</h3>

항목 | 평균 응답 시간 | p95 응답 시간 | 처리량
-- | -- | -- | --
v1 기본 | 114.8ms | 161.76ms | 22.20 req/s
v2 기본 | 3.13ms | 3.73ms | 24.68 req/s
v1 고부하 | 786.16ms | 1550ms | 46.89 req/s
v2 고부하 | 2.92ms | 3.76ms | 83.19 req/s
