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

### 4.1.2 Open, final, abstract modifier: final is default
- Trong Kotlin mọi func của class cha **mặc định là final** để tránh cho các subclass tự ý override khi mình không muốn
- Nếu bạn muốn cho phép tạo SubClass của một Class, bạn cần đánh dấu Class với keyword _open_
- Ngoài ra bạn phải thêm _open_ cho toàn bộ các _fun_ và _properties_ mà bạn muốn SubClass được override

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/open_final_abstract/open_1.png)

- Các _fun_ được _override_ từ _ParentClass_ hoặc _interface_ default là _open_, nếu ban muốn thay đổi, hoặc ngăn cấm không muốn cho kế thừa _function_ này nữa, bạn cần chỉ định function đó là _final_:

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/open_final_abstract/open_final_abs_2.png)

> Bên lề: **Open classes and smart casts**
 Một trong những lợi ích quan trọng khi class _default_ là _final_ là chúng cho phép _smart cast_ trong nhiều trường hợp.
 
> _Smart Cast_ chỉ có thể sử dụng với các properties là _val_ và nó sẽ không có _custom accessor_.

> Yêu cầu này nghĩa là _property_ phải là _final_, nếu không một _SubClass_ có thể _override_ property đó và định nghĩa một _custom accessor_, phá vỡ _requirement_ chính của _Smart Casts_.

> Vì _properties_ mặc định là _final_, bạn có thể sử dụng _smart casts_ với hầu hết  các _properties_ mà cóc cần chỉ định rõ ràng kiểu của nó, điều này giúp tăng khả năng biểu diễu code.

- Trong Kotlin cũng như Java bạn có thể khai báo một class là _abstract_, và class này không được được khởi tạo
- Một _abstract_ class thường sẽ chứa những _abstract member_ không có _body_ và phải được _override_ từ SubClass
- Abstract member luôn là _open_ vì thế bạn cóc cần chỉ định nó là_open_

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/open_final_abstract/open_final_abs_3.png)

![](https://github.com/nguyenhuutho/Kotlin-Action/blob/master/wiki/images/open_final_abstract/open_final_abs_4.png)

- Bảng trên mô tả các modifier trong class
- Trong _interface_ bạn không được sử dụng: _final, open, abstract_
- Các member trong _Interface_ luôn là _open_ bạn không được khai báo là _final_, nó là _abs func_ nếu nó ko có _body_

>> Mẹo: Giống như Java, một class có thể impl nhiều interface nhưng chỉ extends được từ một class khác
