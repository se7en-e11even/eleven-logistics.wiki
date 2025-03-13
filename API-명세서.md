### USER
| 기능 | Method | URL |
| --- | --- | --- |
| 로그인	| POST	| /auth/signin |
| 로그아웃	| POST	| /auth/signout |
| 회원가입	| POST	| /auth/signup |
| 회원 조회	| GET	| /users/{id} |
| 회원 수정	| PATCH	| /users/{id} |
| 회원 삭제	| DELETE	| /users/{id} |
| 회원 전체 조회	| GET	| /users |

### SLACK
| 기능 | Method | URL |
| --- | --- | --- |
| 슬랙 메시지 생성	| POST	| /api/slack |
| 슬랙 메시지 조회	| GET	| /api/slack/{slack_id} |
| 슬랙 메시지 수정	| PUT	| /api/slack/{slack_id} |
| 슬랙 메시지 삭제	| DELETE	| /api/slack/{slack_id} |
| 슬랙 메시지 검색	| GET	| /api/slack |

### DELIVERY
| 기능 | Method | URL |
| --- | --- | --- |
| 배송 생성	| POST	| /api/delivery |
| 배송 조회	| GET	| /api/delivery/{delivery_id} |
| 배송 수정	| PATCH	| /api/delivery/{delivery_id} |
| 배송 삭제	| DELETE	| /api/delivery/{delivery_id} |
| 배송 검색	| GET	| /api/delivery |

### DELIVERY_ROUTE
| 기능 | Method | URL |
| --- | --- | --- |
| 배송 경로 생성	| POST	| /api/delivery/{delivery_id}/routes |
| 배송 경로 조회	| GET	| /api/delivery/{delivery_id}/routes/{route_id} |
| 배송 경로 수정	| PATCH	| /api/delivery/{delivery_id}/routes/{route_id} |
| 배송 경로 삭제	| DELETE	| /api/delivery/{delivery_id}/routes/{route_id} |
| 배송 경로 검색	| GET	| /api/delivery/{delivery_id}/routes |

### DELIVERY_PERSON
| 기능 | Method | URL |
| --- | --- | --- |
| 배송 담당자 생성	| POST	| /api/delivery/{delivery_id}/persons |
| 배송 담당자 조회	| GET	| /api/delivery/{delivery_id}/persons/{person_id} |
| 배송 담당자 수정	| PATCH	| /api/delivery/{delivery_id}/persons/{person_id} |
| 배송 담당자 삭제	| DELETE	| /api/delivery/{delivery_id}/persons/{person_id} |
| 배송 담당자 검색	| GET	| /api/delivery/{delivery_id}/persons |

### HUB
| 기능 | Method | URL |
| --- | --- | --- |
| 허브 생성	| POST	| /api/hub |
| 허브 조회	| GET	| /api/hub/{hub_id} |
| 허브 수정	| PUT	| /api/hub/{hub_id} |
| 허브 삭제	| DELETE	| /api/hub/{hub_id} |
| 허브 검색	| GET	| /api/hub |

### HUB_ROUTE
| 기능 | Method | URL |
| --- | --- | --- |
| 허브 경로 추가	| POST	| /api/hub/routes |
| 허브 경로 단건 조회	| GET	| /api/hub/routes/{route_id} |
| 허브 경로 수정	| PUT	| api/hub/routes/{route_id} |
| 허브 경로 삭제	| DELETE	| /api/hub/routes/{route_id} |
| 허브 경로 전체 조회	| GET	| /api/hub/routes |

### COMPANY
| 기능 | Method | URL |
| --- | --- | --- |
| 업체 생성	| POST	| /api/company |
| 업체 조회	| GET	| /api/company/{company_id} |
| 업체 수정	| PUT	| /api/company/{company_id} |
| 업체 삭제	| DELETE	| /api/company/{company_id} |
| 업체 검색	| GET	| /api/company |

### PRODUCT
| 기능 | Method | URL |
| --- | --- | --- |
| 상품 생성	| POST	| /api/products |
| 상품 조회	| GET	| /api/products/{product_id} |
| 상품 수정	| PUT	| /api/products/{product_id} |
| 상품 삭제	| DELETE	| /api/products/{product_id} |
| 상품 검색	| GET	| /api/products |

### ORDER
| 기능 | Method | URL |
| --- | --- | --- |
| 주문 생성	| POST	| /api/orders |
| 주문 조회	| GET	| /api/orders/{order_id} |
| 주문 수정	| PUT	| /api/orders/{order_id} |
| 주문 삭제	| DELETE	| /api/orders/{order_id} |
| 주문 검색	| GET	| /api/order |