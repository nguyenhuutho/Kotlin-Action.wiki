- Sealed Classes được sử dụng để hạn chế phân cấp của class. Khi mà một value có thể là một trong các type từ set limited và không thể có các type khác ngoài cái set đó.
- Hiểu theo nghĩa khác thì nó là extension của Enum classes: tập hợp các type của enum cũng bị hạn chế, nhưng mỗi enum tồn tại duy nhất như là một thể hiện, trái lại một subClass của một sealed class có thể có nhiều thể hiện có thể có trạng thái
- Để khai báo một Sealed Class, thêm từ khóa _sealed_ đằng trước class name của một class.
- Một sealed class có thể có subClass, nhưng tất cả chúng phải được khai báo trong cùng 1 file .kt

``` sealed class Expr
 data class Const(val number: Double) : Expr()
 data class Sum(val e1: Expr, val e2: Expr) : Expr()
 object NotANumber : Expr()

 fun eval(expr : Expr) : Double = when(expr) {
      is Const -> expr.number
      is Sum -> eval(expr1) + eval(expr2)
      NotANumber -> Double.NaN
}
```

- Chú ý là classes extends subclass của một sealed class (kế thừa gián tiếp) có thể đặt ở bất cứ đâu, k nhất thiết cùng một file .kt
- Lợi ích chính khi sử dụng Sealed class là khi bạn sử dụng chúng trong một _when expression_. Nếu nó có thể verify được tất cả các statement trong tất cả các case --> bạn sẽ không phải sử dụng nhánh _else_ nữa