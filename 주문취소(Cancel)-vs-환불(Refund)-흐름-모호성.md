***문제 배경***

처음에는 결제 취소와 환불을 같은 컨트롤러에서 처리했다.

그러나 배송 전 취소 / 배송 후 환불을 구분하지 않아 로직이 꼬였고,
관리자 환불관리 페이지(adminRefund.jsp)에서도 API 호출이 중복되는 문제가 발생했다.

⛔ ***Before***
<pre><code>
__// 하나의 메소드에서 취소/환불 모두 처리 (로직 혼재)__
@PostMapping("/payment/cancel")
public String cancelPayment(@RequestParam Long orderId) {
    OrderVO order = orderService.find(orderId);
    if ("배송중".equals(order.getStatus())) {
        refundService.refund(order); __// 환불__
    } else {
        paymentService.cancel(order); __// 단순 취소__
    }
    return "success";
}</code></pre>

✅ ***After***
<pre><code>
__// 배송 전: 단순 취소__
@PostMapping("/payment/cancel")
public String cancelBeforeShipping(@RequestParam Long orderId) {
    OrderVO order = orderService.find(orderId);
    if (!"배송전".equals(order.getStatus())) throw new IllegalStateException();
    return paymentService.cancel(order); __// PG사 결제 취소 API 호출__
}

__// 배송 후: 환불 처리__
@PostMapping("/refund/request")
public String requestRefund(@RequestBody RefundVO refund) {
    OrderVO order = orderService.find(refund.getOrderId());
    if (!"배송중".equals(order.getStatus())) throw new IllegalStateException();
    refundService.saveRefund(refund); _// DB에 환불 요청 기록_
    return refundService.processRefund(refund); _// PG사 환불 API 호출_
}</code></pre>


👉 ***Cancel*** = ***배송 전 단순 결제 취소***,

👉 ***Refund*** = ***배송 후 환불 요청*** + ***처리*** 로 명확히 분리.