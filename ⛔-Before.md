`
// 공통 결제 처리 - 회원/비회원 모두 사용 (문제 발생)
@PostMapping("/payment/ready")
public String readyPayment(@RequestBody PaymentVO vo) {
    if (session.getAttribute("userId") != null) {
        vo.setUserId((String) session.getAttribute("userId"));
    }
    // 비회원 처리도 동일 로직 → orderKey 누락 위험
    return paymentService.ready(vo);
}`