# Dự án Spring Boot theo kiến trúc DDD - Vé tàu tết - Học tập cơ bản

Ngắn gọn: dự án Java Spring Boot theo kiến trúc nhiều module, dùng Maven, phục vụ mục đích học tập cơ bản.

## Cấu trúc chính
- `pom.xml` (root): parent pom
- Modules:
  - `xxxx-application` — logic ứng dụng
  - `xxxx-controller` — các controller REST
  - `xxxx-domain` — model / domain
  - `xxxx-infrastructure` — cơ sở hạ tầng (DB, tích hợp)
  - `xxxx-start` — module để chạy ứng dụng (entrypoint)
- `environment/`: cấu hình môi trường (docker-compose, Prometheus, nginx, MySQL init, ...)
  - `environment/docker-compose-dev.yml`
  - `environment/prometheus/prometheus.yml`
  - `environment/mysql/init/ticket_init.sql`

## Công nghệ
- Java (Spring Boot)
- Maven
- MySQL
- Prometheus (metrics), Node Exporter, MySQL Exporter, Redis Exporter
- Docker / Docker Compose

## Yêu cầu trước khi chạy
- JDK 17+ (hoặc phiên bản dự án yêu cầu)
- Maven 3.6+
- Docker & Docker Compose (nếu dùng container)
- Trên Windows, `host.docker.internal` sẵn có để truy cập host từ container

## Chạy nhanh bằng Maven (local)
1. Build toàn bộ:
   - `mvn clean package -DskipTests`
2. Chạy module start:
   - `mvn -pl xxxx-start spring-boot:run`
   - Hoặc chạy jar sau khi build: `java -jar xxxx-start/target/xxxx-start-*.jar`

## Chạy bằng Docker Compose (dev)
1. Khởi tạo stack:
   - `docker-compose -f environment/docker-compose-dev.yml up -d`
2. Kiểm tra logs:
   - `docker-compose -f environment/docker-compose-dev.yml logs -f`

## Cấu hình metrics / giám sát
- Prometheus config: `environment/prometheus/prometheus.yml`
- Spring Boot actuator metrics endpoint (mặc định trong config): `http://host.docker.internal:1122/actuator/prometheus`
- Các exporter mặc định (theo `prometheus.yml`):
  - Node Exporter: `host.docker.internal:9100`
  - MySQL Exporter: `host.docker.internal:9104`
  - Redis Exporter: `host.docker.internal:9121`

## Database
- Script khởi tạo: `environment/mysql/init/ticket_init.sql`
- Dữ liệu MySQL được cấu hình trong `environment/data/db_data` (dùng khi chạy container MySQL)

## Kiểm thử
- Chạy test bằng Maven:
  - `mvn test`
- Chạy test cho module cụ thể:
  - `mvn -pl xxxx-application test`

## Debug / Dev tips
- Tập trung chỉnh sửa trong các module `xxxx-*`; entrypoint là `xxxx-start`.
- Nếu thay đổi cấu hình Docker/Prometheus, khởi lại service tương ứng.
- Trên Windows, dùng `host.docker.internal` để truy cập service host từ container.

## Góp ý & phát triển
- Đây là dự án học tập; triển khai rõ ràng, thêm test unit/integration khi mở rộng.
- Tách rõ responsibility giữa `domain`, `infrastructure`, `controller`.
