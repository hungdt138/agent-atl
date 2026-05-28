# Atlassian Agent

#### Hỗ trợ (hầu hết mọi phiên bản):
* JIRA Software
* JIRA Core
* JIRA Service Desk
* JIRA plugin: Capture
* JIRA plugin: Training
* JIRA plugin: Portfolio
* Confluence
* Confluence plugin: Questions
* Confluence plugin: Team Calendars
* Bamboo
* Bitbucket
* FishEye
* Crowd
* Crucible

## Hướng dẫn sử dụng

### Ưu điểm
* Hỗ trợ hầu hết tất cả các sản phẩm của Atlassian, đồng thời hỗ trợ cả các plugin đi kèm.
* Hỗ trợ chế độ Data Center.
* So với các phương pháp crack truyền thống, phương pháp này giúp bạn dễ dàng nâng cấp dịch vụ của mình mà không cần phải thực hiện crack lại từ đầu.
* Cung cấp công cụ tạo khóa (keygen) dạng dòng lệnh dựa trên Java, giúp sử dụng thuận tiện hơn trong môi trường Terminal.
* Dự án mã nguồn mở, bạn hoàn toàn kiểm soát và biết rõ những gì đang diễn ra trong quá trình kích hoạt.

### Tải về trực tiếp
* Tải xuống trực tiếp gói phát hành (release package) từ mục Releases của dự án này.

### Tự biên dịch
* Clone mã nguồn của dự án này, thực hiện lệnh `mvn package` tại thư mục chứa file `pom.xml` để tiến hành biên dịch.
* *Nếu bạn không hiểu những bước trên nói gì, tốt nhất hãy tải trực tiếp gói đã được biên dịch sẵn của tôi.*

### Trợ giúp sử dụng
* Nếu bạn đã có file `atlassian-agent.jar`, hãy chạy lệnh `java -jar atlassian-agent.jar` để xem hướng dẫn trợ giúp được in ra.
* Tài liệu trợ giúp ở đây sẽ lấy dịch vụ Confluence của Atlassian làm ví dụ.

**Các phiên bản mới của dịch vụ Atlassian (chỉ mới thử nghiệm trên Bitbucket) đã thêm tính năng xác thực băm chứng chỉ (certificate hash validation), cần phải sửa đổi mã nguồn dựa trên vị trí của thư viện hỗ trợ "atlassian-extras-decoder-v2": `io.zhile.crack.atlassian.agent.KeyTransformer#handleLicenseDecoder`**

### Cấu hình Agent (Dành cho các công cụ dùng Tomcat)
1. Đặt file `atlassian-agent.jar` ở một vị trí an toàn mà bạn sẽ không vô tình xóa mất (tất cả các dịch vụ Atlassian trên máy chủ của bạn đều có thể dùng chung một file `atlassian-agent.jar` này).
2. Thiết lập biến môi trường `CATALINA_OPTS` (đây thực chất là biến môi trường của Tomcat, dùng để chỉ định các tham số đi kèm khi khởi chạy chương trình Java), thêm tham số `-javaagent` vào. Cụ thể bạn có thể làm theo các cách sau:
   * Bạn có thể thêm lệnh: `export CATALINA_OPTS="-javaagent:/path/to/atlassian-agent.jar ${CATALINA_OPTS}"` vào các tệp như `.bashrc` hoặc `.bash_profile`.
   * Bạn có thể thêm lệnh: `export CATALINA_OPTS="-javaagent:/path/to/atlassian-agent.jar ${CATALINA_OPTS}"` vào tệp `setenv.sh` hoặc `setenv.bat` (dành cho Windows) nằm trong thư mục `bin` của nơi cài đặt dịch vụ.
   * Bạn cũng có thể khởi chạy trực tiếp dịch vụ bằng dòng lệnh: `CATALINA_OPTS="-javaagent:/path/to/atlassian-agent.jar" /path/to/start-confluence.sh`.
   * Hoặc bất kỳ phương pháp thay đổi biến môi trường nào khác mà bạn biết, nhưng nếu trên máy của bạn có các dịch vụ Tomcat không liên quan khác đang chạy, khuyến cáo không nên thay đổi biến môi trường `CATALINA_OPTS` toàn cục.
3. Nếu bạn muốn kiểm tra xem cấu hình đã thành công chưa, bạn có thể thực hiện như sau:
   * Chạy lệnh tương tự: `ps aux | grep java` để tìm tiến trình tương ứng và kiểm tra xem tham số `-javaagent` đã được thêm chính xác hay chưa.
   * Trong tệp nhật ký (log) của Tomcat, ví dụ như `/path/to/confluence/logs/catalina.out`, bạn sẽ tìm thấy dòng chữ output: `========= agent working =========`.

### Cấu hình dành riêng cho Bitbucket
Đối với Bitbucket, cách cấu hình sẽ khác biệt so với các dịch vụ sử dụng Tomcat thông thường. Bạn cần bổ sung cấu hình sau vào tệp `_start-webapp.sh` (nằm trong thư mục `/atlassian/bitbucket/8.1.0/bin` hoặc thư mục tương đương trên hệ thống của bạn):

```bash
JVM_SUPPORT_RECOMMENDED_ARGS="-javaagent:/data/atlassian/shared/atlassian-agent-jar-with-dependencies.jar -Djava.protocol.handler.pkgs=org.apache.felix.framework.URLHandlersStreamHandlerFactory \
--add-opens java.base/jdk.internal.loader=ALL-UNNAMED \
--add-opens java.base/java.lang=ALL-UNNAMED \
--add-opens java.base/java.io=ALL-UNNAMED \
--add-opens java.base/java.util=ALL-UNNAMED \
--add-opens java.base/java.util.concurrent=ALL-UNNAMED \
--add-opens java.base/sun.nio.ch=ALL-UNNAMED \
--add-opens java.naming/com.sun.jndi.ldap=ALL-UNNAMED \
--add-opens java.naming/javax.naming.spi=ALL-UNNAMED \
--add-exports java.base/sun.security.x509=ALL-UNNAMED \
--add-exports java.base/sun.security.util=ALL-UNNAMED \
-Dplugin.bitbucket-mesh.enabled=false"
```

*Lưu ý: Cấu hình trên yêu cầu hệ thống sử dụng Java 11 trở lên (do sử dụng các tham số `--add-opens` và `--add-exports` để mở khóa các mô-đun Java).*


### Sử dụng KeyGen
* Đảm bảo rằng bạn đã cấu hình agent thành công theo hướng dẫn phía trên.
* Khi bạn chạy thử lệnh `java -jar /path/to/atlassian-agent.jar`, bạn sẽ thấy hướng dẫn về các tham số của KeyGen.
* Vui lòng đọc kỹ tác dụng của từng tham số, đặc biệt là phạm vi giá trị của tham số `-p`.
* Trong quá trình cài đặt dịch vụ Atlassian, bạn sẽ thấy một mã Server ID có dạng như: `AAAA-BBBB-CCCC-DDDD`, hãy ghi lại mã này.
* **Lệnh tạo key mẫu (ví dụ tạo key cho Confluence chế độ Data Center):**
  ```bash
  java -jar /path/to/atlassian-agent.jar -d -p conf -m test@test.com -n test -o test -s AAAA-BBBB-CCCC-DDDD
  ```
  *(Giải thích: `-d` chọn chế độ Data Center, `-p conf` chọn sản phẩm Confluence, `-m` email đăng ký, `-n` tên người dùng, `-o` tên tổ chức, `-s` mã Server ID của bạn)*
* Chạy KeyGen với các tham số chính xác sẽ hiển thị mã kích hoạt đã được tính toán trong Terminal.
* Sao chép mã kích hoạt đó và dán vào trang kích hoạt của dịch vụ bạn muốn sử dụng.

### Tuyên bố miễn trừ trách nhiệm
* Dự án này chỉ phục vụ cho mục đích học tập và nghiên cứu cá nhân, nghiêm cấm sử dụng cho mục đích thương mại!
* Đối với mục đích thương mại, vui lòng mua bản quyền chính thức từ [Atlassian](https://www.atlassian.com), xin cảm ơn sự hợp tác của bạn!
* Dự án này sử dụng giấy phép nguồn mở `GNU General Public License v3.0`!
* Không được phép chê bai mã nguồn của tôi viết tệ, đối với tôi `PHP` mới là ngôn ngữ tốt nhất thế giới (không phục thì tranh luận nha).

### Giao lưu & Liên hệ
* Mở một issue mới trong dự án này.
* Chào mừng bạn cùng tham gia đóng góp và hoàn thiện dự án này, vui lòng gửi Pull Request (PR).
* Bạn có thể tham gia nhóm QQ: 30347511 để giao lưu trực tuyến với tôi.
* Truy cập trang web: [https://zhile.io](https://zhile.io) để lại lời nhắn cho tôi.