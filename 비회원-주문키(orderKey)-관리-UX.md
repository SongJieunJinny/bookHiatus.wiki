**문제 배경**

비회원 주문은 이메일 + 비밀번호 방식으로 조회하려 했으나,
보안 취약점(이메일 유출 시 도용 가능)과 UX 복잡성이 문제였다.

최종적으로 **orderKey(UUID)** + **이메일** 조합으로만 조회 가능하도록 수정했다.

**고민**

이메일 발송 방식: orderKey를 이메일로 전송할까?

UX 단순화: orderKey를 즉시 발급해 화면에서 복사 가능하게 할까?

📌 결과적으로 **즉시 복사 방식** 을 선택 → 이메일 전송 지연/스팸 문제 제거.

⛔ **Before**
<pre><code>
// 비회원 주문 조회 (이메일 + 비밀번호 → 보안 취약)
@PostMapping("/guest/order/view")
public OrderVO viewGuestOrder(@RequestParam String email, @RequestParam String pw) {
    return guestService.findByEmailAndPw(email, pw);
}</code></pre>

✅ **After**
<pre><code>
// 비회원 주문 조회 (orderKey + email 조합만 허용)
@PostMapping("/guest/order/view")
public OrderVO viewGuestOrder(@RequestParam String email, @RequestParam String orderKey) {
    return guestService.findByOrderKey(email, orderKey);
}

// Guest 테이블
CREATE TABLE guest (
  guest_id BIGINT AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(100) NOT NULL,
  order_key VARCHAR(255) NOT NULL UNIQUE,
  ...
);</code></pre>


👉 이메일만 유출돼도 안전.

👉 *orderKey*는 예측 불가능한 UUID 기반 → 무차별 대입 공격 방지.