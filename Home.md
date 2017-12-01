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
Chúng ta sẽ bắt đầu với cách khai báo và implementing interfaces.
Interface trong Kotlin tương tự trong Java 8: chúng có thể chứa những abstract method, cũng như impl những method không phải abstract (tương tự java 8 default method) nhưng chúng không chứa bất kì trạng thái nào

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/interface_1.png)

Cách khai báo interface với 1 abstract method
Tất cả các class kp là abstract khi impl cái interface kia thì phải cung cấp implementation của cái method kia kìa, Ok
Dưới đây là cách impl interface:

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/interface_2.png)

Kotlin sử dụng dấu hai chấm ":" đằng sau class name thay thế cho extends và implement đang sử dụng trong java
Interface method trong Kotlin có thể có default implementation. Không giống trong Java 8 nó không cần keyword **default**, mà nó chỉ cần cung cấp body cho method

Thêm default method cho _Clickable_ interface 

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/interface_3.png)

Nếu bạn impl interface _Clickable_ bạn cần phải override method _click()_
Bạn có thể define lại method _showOff()_ hoặc cóc cần nếu bạn không sử dụng hoặc dùng default

Giả sử bạn có 1 interface khác cũng define method _showOff()_ như nầy:

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/interface_4.png)

Điều quái gì xảy ra nếu bạn imple cả 2 interface đều chó method _showOff()_

**Note: Class Button sẽ phải override  public fun showOff() bởi vì nó kế thừa nhiều impl của nó**

Bạn buộc phải override fun _showOff()_ nếu không trình biên dịch sẽ báo lỗi

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/interface_5.png)

Vì cùng impl fun _showOff()_ nên lúc này phải phân biệt xem nên dùng super của thằng nào
nên ta sẽ sử dụng :
**super<Clickable>.showOff() để phân biệt**

Tạo thể hiện của class Button và impl interface nào

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/interface_6.png)
