- Ta thường tạo ra những class chả làm mẹ gì ngoài việc giữ data
- Trong các class như thế thường có một số func chuẩn như equal, hashcode ...
- Trong Kotlin thì nó là _data class_


>_**data class User(val name: String, val age: Int)**_


- Trình biên dịch sẽ tự động _nhận ra_ tất cả các properties được khai báo trong primary constructor của _data class_:
> equal()/ hashCode()

> toString()

> componentN() function

> copy()

- Nếu 1 trong số các func trên được khai báo lại thì trình biên dịch sẽ dùng phương thức đã bị khai báo lại mà sẽ k tự sinh ra nữa.
- Để đảm bảo _tính nhất quán_ và _ngữ nghĩa_ khi tự động sinh code, data classes phải tuân theo những quy định sau:
**  Primary constructor cần ít nhất một params
** Tất cả các params đều phải là _var_ hoặc _val_
** Data class không thể là _abstract, open, sealed hoặc inner_

- Data class có thể extends từ class khác
- Có thể sử dụng default value cho params của data classes

## Copying

Thường khi mà chúng ta muốn copy một object để thay đổi một số properties của nó và giữ một số properties k đổi, đó là những gì mà func _copy()_ thực hiện:

>**_fun copy(name: String = this.name, age: Int = this.age) = User(name, age)_**

Và chúng ta có thể sử dụng như này:

>**_val jack = User(name = "Jack", age = 1)_**

>**val olderJack = jack.copy(age = 2)_**

## Data Classes và Destructuring Declarations
_Component functions_ được sinh ra cho _data classes_ cho phép chúng sử dụng ở *destructuring declarations*:

> **_val jane = User("Jane", 35)_**

> **_val (name, age) = jane_**

> **_println("$name, $age years of age") // prints "Jane, 35 years of age"_**

