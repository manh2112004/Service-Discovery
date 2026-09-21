# 🧭 Service Discovery (Netflix Eureka Server)

`Service-Discovery` là thành phần hạ tầng cốt lõi trong hệ thống Microservices của **JobHuntly**, sử dụng **Spring Cloud Netflix Eureka Server** nhằm cung cấp cơ chế đăng ký và định danh dịch vụ động (Dynamic Service Registration & Health Monitoring) cho toàn bộ các microservices.

---

## 📌 Thông tin tổng quan

- **Tên ứng dụng**: `service-discovery`
- **Port mặc định**: `8761`
- **Eureka Dashboard**: `http://localhost:8761`
- **Tự đăng ký với chính nó**: `false`

---

## 🏗 Cơ chế Hoạt động

```mermaid
flowchart TD
    Eureka[Eureka Server :8761]

    subgraph Microservices Cluster
        US[UserService :8081] -->|Register & Heartbeat 30s| Eureka
        PS[ProfileService :8082] -->|Register & Heartbeat 30s| Eureka
        CS[CompanyService :8083] -->|Register & Heartbeat 30s| Eureka
        JS[JobService :8084] -->|Register & Heartbeat 30s| Eureka
        AS[ApplicationService :8085] -->|Register & Heartbeat 30s| Eureka
        RS[ResumeService :8086] -->|Register & Heartbeat 30s| Eureka
        NS[NotificationService :8087] -->|Register & Heartbeat 30s| Eureka
    end

    Gateway[Kong API Gateway] -.->|Tra cứu IP / Routing| Eureka
```

---

## ⚙ Cấu hình (`application.yaml`)

```yaml
server:
  port: 8761

spring:
  application:
    name: service-discovery

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
  server:
    enable-self-preservation: false
```

---

## 🖥 Giao diện Quản trị Dashboard

Sau khi khởi chạy, truy cập vào `http://localhost:8761` trên trình duyệt để theo dõi:
- **Instances currently registered with Eureka**: Danh sách các service đang online kèm IP và cổng.
- **General Info**: Thông tin bộ nhớ RAM, CPU, thời gian uptime.
- **DS Replicas**: Trạng thái cụm máy chủ Eureka (nếu có cấu hình High Availability).

---

## 🏃 Hướng dẫn chạy Service

```bash
cd Service-Discovery
mvn spring-boot:run
```
