# Welcome to the Kotlin wiki!
### 3.7 Summary
* Kotlin không định nghĩa Collection của riêng nó và nó **extends** Java collection
* Khai báo **Default value** cho **Function Parameters** là một cách tuyệt vời để để định nghĩa các **Overload function** và cú pháp **Name Args** làm cho function khi được gọi sẽ rõ ràng và dễ đọc hơn
* Function và Properties có thể khai báo trực tiếp ở một File.kt, không chỉ dễ đọc hơn mà nó còn là cách cấu trúc code linh động, hợp lý hơn
* **Extension function** và **Extension Properties** cho phép bạn **extends** API của bất cứ class nào, bao gồm cả những class trong external libs, mà không cần modifying source code của thư viện đó
* **Infix** giúp method được gọi như là method có 1 agrs
* Kotlin cung cấp một lượng lớn các **func xử lý String** cho cả Regular Expression và Plain String
* **Tripble-quotes String** cung cấp cho ta một cách clean để viết Expression khi mà muốn viết một đoạn Expression dài và phức tạp
* **Local function** giúp bạn cấu trúc code sạch hơn và tránh duplicate code


 
# Chap 4 [Classes, Objects, Interfaces] {Page 78}
_Ở chương này chúng ta sẽ bàn luận đến một số vấn đề sau:_
1. Classes and interfaces
1. Nontrivial properties and constructors
1. Data classes and class delegation
1. Using the object keyword

Trong chương này, chúng ta sẽ đi sâu hơn và cách mà class trong Kotlin hoạt động, bạn sẽ thấy cú pháp để khai báo một class. Bạn sẽ biết cách khai báo method hoặc properties, sử dụng primary contructor và làm việc với enums. Và nhiều hơn thế

## 4.1 Defining class hierarchies
### 4.1.1 Interface in Kotlin: method with default implementations
