## 👤User & Guest (사용자 기능)

### 🛡️인증 (Authentication) & 회원 관리
| Method | Endpoint                 | Description                          |
| ------ | ------------------------ | ------------------------------------ |
| POST   | `/user/join.do`          | 회원가입 (BCrypt 암호화 비밀번호 저장) |
| POST   | `/login`                 | 로그인 (Spring Security 기반)         |
| POST   | `/user/findPw.do`        | 이메일 인증번호 발송 및 비밀번호 재설정 |
| GET    | `/user/mypage.do`        | 마이페이지 정보 조회                   |
| POST   | `/user/mypage/update.do` | 회원 정보 수정                        |

### 🛒주문 (Order)
| Method | Endpoint                                                      | Description                                 |
| ------ | ------------------------------------------------------------- | ------------------------------------------- |
| POST   | `/order/insertOrder.do`                                       | (회원) 주문 생성                             |
| POST   | `/guest/insertOrder.do`                                       | (비회원) 주문 생성 (UUID기반 orderKey 발급)   |
| GET    | `/order/orderDetailsView.do?orderId={id}`                     | (회원) 주문 상세 정보 조회                    |
| POST   | `/guest/orderDetailsView.do?guestId={guestId}&orderKey={key}` | (비회원) 주문 상세 조회 (이메일+orderKey 조합) |

### 💳결제 (Payment)
| Method | Endpoint                          | Description        |
| ------ | --------------------------------- | ------------------ |
| POST   | `/payment/kakao/ready.do`         | KakaoPay 결제 준비  |
| POST   | `/payment/kakao/approve.do`       | KakaoPay 결제 승인  |
| POST   | `/payment/kakao/cancelPayment.do` | KakaoPay 결제 취소  |
| POST   | `/payment/toss/prepare.do`        | TossPay 결제 준비   |
| POST   | `/payment/toss/confirm.do`        | TossPay 결제 승인   |
| POST   | `/payment/toss/cancelPayment.do`  | TossPay 결제 취소   |

### 🔄환불(Refund) & 주문취소
| Method | Endpoint                                        | Description                     |
| ------ | ----------------------------------------------- | --------------------------------|
| POST   | `/refund/requestRefund.do`                      | 환불 요청 (배송 전/후 분기 처리)  |
| GET    | `/refund/status.do?orderId={id}&paymentNo={no}` | 환불 상태 조회                   |

### 📝게시판 (공지/Q&A/이벤트) & 리뷰
| Method | Endpoint                            | Description                |
| ------ | ----------------------------------- | -------------------------- |
| GET    | `/board/noticeList.do`              | 공지사항 목록               |
| GET    | `/board/noticeView.do?boardNo={id}` | 공지사항 상세               |
| POST   | `/board/noticeWrite.do`             | 공지사항 작성               |
| GET    | `/board/qnaList.do`                 | Q&A 목록                   |
| GET    | `/board/qnaView.do?qnaNo={id}`      | Q&A 상세                   |
| POST   | `/board/qnaWrite.do`                | Q&A 작성                   |
| GET    | `/board/eventList.do`               | 이벤트 목록                 |
| POST   | `/board/eventWrite.do`              | 이벤트 등록 (Book 연동 팝업) |
| POST   | `/comment/insertComment.do`         | 댓글/리뷰 등록              |
| POST   | `/comment/updateComment.do`         | 댓글 수정                  |
| POST   | `/comment/deleteComment.do`         | 댓글 삭제                  |
| POST   | `/comment/reportComment.do`         | 댓글 신고                  |
| POST   | `/commentLove/toggle.do`            | 댓글 좋아요 토글            |
| POST   | `/commentRating/rate.do`            | 리뷰 별점 등록/수정         |


## 🛠Admin (운영자 기능)

### 📊대시보드, 매출, 일정
| Method | Endpoint             | Description                                |
| ------ | ------------------------------ | -------------------------------- |
| GET    | `/admin/index.do`              | 관리자 메인 페이지 및 대시보드     |
| GET    | `/admin/sales/chart`           | 매출(Line), 일정(Bar) 차트 데이터 |
| GET    | `/admin/sales/getSalesData`    | 도서별/일별 매출 조회             |
| GET    | `/admin/sales/getSalesChart`   | 매출 차트 데이터                  |
| GET    | `/admin/schedule/list`         | 일정 목록 조회                    |
| POST   | `/admin/schedule/insert`       | 일정 등록                        |
| POST   | `/admin/schedule/update`       | 일정 수정                        |
| POST   | `/admin/schedule/delete`       | 일정 삭제                        |

### ⚙️상품 관리 (도서, 추천, 재고)
| Method | Endpoint                        | Description                            |
| ------ | ------------------------------- | -------------------------------------- |
| POST   | `/admin/books/bookInsert`       | 도서 등록 (Naver Book API 자동입력 지원) |
| POST   | `/admin/books/bookUpdate`       | 도서 수정                               |
| POST   | `/admin/books/bookDelete`       | 도서 삭제                               |
| POST   | `/admin/recommend/add`          | 추천 도서 등록                          |
| POST   | `/admin/recommend/update`       | 추천 도서 수정                          |
| POST   | `/admin/recommend/delete`       | 추천 도서 삭제                          |
| POST   | `/admin/books/updateInventory`  | 수량/판매상태 인라인 즉시 저장           |

### 📦주문 및 운영 관리 (주문, 환불, 신고, 회원)
| Method | Endpoint                                         | Description                            |
| ------ | ------------------------------------------------ | -------------------------------------- |
| GET    | `/admin/adminGuestOrderInfo/getGuestOrderDetail` | (비회원) 주문 상세 조회                  |
| POST   | `/admin/adminGuestOrderInfo/updateGuestOrder`    | (비회원) 주문 상태 업데이트              |
| GET    | `/admin/adminUserOrderInfo/getOrderDetail`       | (회원) 주문 상세 조회                    |
| POST   | `/admin/adminUserOrderInfo/updateUserOrder`      | (회원) 주문 상태 업데이트                |
| POST   | `/admin/adminRefund/updateRefundStatus`          | 관리자 환불 상태 변경 (결제취소 API 연동) |
| GET    | `/admin/getComplainDetail`                       | 신고 상세 조회                           |
| POST   | `/admin/updateComplainStatus`                    | 신고 상태 업데이트                       |
| GET    | `/admin/getUserList`                             | (회원) 목록 조회                         |
| POST   | `/admin/updateUser`                              | (회원) 정보 수정                         |