# Reflection — Day 18 Lakehouse Lab

## Anti-pattern: Dependency & Environment Drift

Anti-pattern dễ vướng nhất của team chúng tôi là **dependency & environment drift** — sự không nhất quán giữa các phiên bản thư viện và môi trường execution.

### Vấn đề Gặp Phải

Trong quá trình lab, chúng tôi gặp nhiều lỗi do version không tương thích giữa PySpark và delta-spark, cũng như sự khác biệt giữa môi trường local và container. Ví dụ:
- `delta-spark==3.2.0` không tương thích với `pyspark==3.4.0`
- Ivy cache không được setup → Maven JARs download lại mỗi lần
- Quyền truy cập thư mục khác nhau giữa local và Docker

### Liên Hệ Với Schema Drift

Anti-pattern này giống với **schema drift** ở chỗ: hệ thống không enforce một "contract" rõ ràng. Nếu schema drift là dữ liệu thay đổi mà không kiểm soát, thì dependency drift là môi trường thay đổi mà không kiểm soát. Cả hai đều dẫn đến lỗi runtime khó debug.

Trong NB1, chúng tôi thấy: nếu không enforce schema, write với schema khác sẽ fail hoặc tạo column mới tự do. Tương tự, nếu không pin version dependencies, code chạy được hôm nay nhưng fail hôm sau khi thư viện update.

### Nguyên Nhân Gốc Rễ

Chúng tôi tập trung vào logic (Spark, Delta) mà chưa chú ý đủ đến **reproducibility** và **environment consistency**. Thiếu chuẩn bị cho dependency (cache, quyền truy cập) làm pipeline fail dù logic đúng — đây là anti-pattern vận hành: không kiểm soát tốt môi trường execution.

### Bài Học & Giải Pháp

1. **Pin version rõ ràng:** `delta-spark==3.2.0` (không phải `delta-spark>=3.0`)
2. **Chuẩn hoá môi trường:** Dùng Docker image cố định (`quay.io/jupyter/pyspark-notebook:spark-3.5.0`)
3. **Setup dependency/cache từ đầu:** Ivy cache volume, pip cache, pre-download JARs

Nếu làm production, điều này có thể gây lỗi ngầm hoặc pipeline không ổn định. Bài học là: **environment consistency là phần của data contract, không phải optional.**
