- Một số APIs mất rất nhiều thời gian để khởi tạo (như là network IO, file IO, CPU - GPU ...) và ứng dụng sẽ bị block cho đến khi chúng được hoàn thành
- Coroutines cung cấp một cách để tránh Block mainThread và thay thế nó một cách ngon hơn và dễ điều khiển hơn.
- Coroutines đơn giản hóa bất đồng bộ bằng cách put các complications vào thư các libs. Logic của program có thể _đưa tuần tự_ vào coroutines, và bên dưới lib sẽ tính toàn bất đồng bộ cho ta. Thư viện bao gồm cả phần callback lại cho ng dùng, đăng kí các event liên quan, thực hiện trên các thread khác nhau, mà vẫn giữ code clean, simple

### Block & Suspending
- Về cơ bản, coroutines sẽ tính toán xem có thể _suspended without blocking a thread_