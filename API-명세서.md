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
| 슬랙 메시지 조회	| GET	| /api/slack/{slackId} |
| 슬랙 메시지 수정	| PUT	| /api/slack/{slackId} |
| 슬랙 메시지 삭제	| DELETE	| /api/slack/{slackId} |
| 슬랙 메시지 검색	| GET	| /api/slack |

### DELIVERY
| 기능 | Method | URL |
| --- | --- | --- |
| 배송 생성	| POST	| /api/deliveries |
| 배송 조회	| GET	| /api/deliveries/{deliveryId} |
| 배송 수정	| PATCH	| /api/deliveries/{deliveryId} |
| 배송 삭제	| DELETE	| /api/deliveries/{deliveryId} |
| 배송 검색	| GET	| /api/deliveries/search |
| 배송 상태 변경 	| PATCH	| /api/deliveries/{deliveryId}/status |

### DELIVERY_ROUTE
| 기능 | Method | URL |
| --- | --- | --- |
| 배송 경로 생성	| POST	| /api/deliveries/{deliveryId}/routes |
| 배송 경로 조회	| GET	| /api/deliveries/{deliveryId}/routes/{routeId} |
| 배송 경로 수정	| PATCH	| /api/deliveries/{deliveryId}/routes/{routeId} |
| 배송 경로 삭제	| DELETE	| /api/deliveries/{deliveryId}/routes/{routeId} |
| 배송 경로 검색	| GET	| /api/deliveries/{deliveryId}/routes/search |
| 배송 경로 상태 변경	| PATCH	| /api/deliveries/{deliveryId}/routes/{routeId}/status |

### DELIVERY_PERSON
| 기능 | Method | URL |
| --- | --- | --- |
| 배송 담당자 생성	| POST	| /api/deliveries/{deliveryId}/persons |
| 배송 담당자 조회	| GET	| /api/deliveries/{deliveryId}/persons/{personId} |
| 배송 담당자 수정	| PATCH	| /api/delivery/{deliveryId}/persons/{personId} |
| 배송 담당자 삭제	| DELETE	| /api/delivery/{deliveryId}/persons/{personId} |
| 배송 담당자 검색	| GET	| /api/delivery/{deliveryId}/persons |

### HUB
| 기능 | Method | URL |
| --- | --- | --- |
| 허브 생성	| POST	| /api/hub |
| 허브 조회	| GET	| /api/hub/{hubId}|
| 허브 수정	| PUT	| /api/hub/{hubId} |
| 허브 삭제	| DELETE	| /api/hub/{hubId} |
| 허브 검색	| GET	| /api/hub/{hubId}/company |
| 허브 검색	| GET	| /api/hub |

### HUB_ROUTE
| 기능 | Method | URL |
| --- | --- | --- |
| 허브 경로 추가	| POST	| /api/hub-routes |
| 허브 경로 단건 조회	| GET	| /api/hub-routes/{routeId} |
| 허브 경로 수정	| PUT	| api/hub-routes/{routeId} |
| 허브 경로 삭제	| DELETE	| /api/hub-routes/{routeId} |
| 허브 경로 전체 조회	| GET	| /api/hub-routes |

### COMPANY
| 기능 | Method | URL |
| --- | --- | --- |
| 업체 생성	| POST	| /api/company |
| 업체 조회	| GET	| /api/company/{companyId} |
| 업체 수정	| PUT	| /api/company/{companyId} |
| 업체 삭제	| DELETE	| /api/company/{companyId} |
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