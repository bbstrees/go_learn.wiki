# strconv包
各种类型转型的包
***
### func ParseBool(str string) (bool, error)
> 将字符串转换为布尔值
>
> 它接受真值：1, t, T, TRUE, true, True
>
> 它接受假值：0, f, F, FALSE, false, False
>
> 其它任何值都返回一个错误。
***
### 将各种类型转换为字符串后追加到 dst 尾部。
```
func AppendInt(dst []byte, i int64, base int) []byte
func AppendUint(dst []byte, i uint64, base int) []byte
func AppendFloat(dst []byte, f float64, fmt byte, prec, bitSize int) []byte
func AppendBool(dst []byte, b bool) []byte
```
### 将各种类型转换为带引号字符串后追加到 dst 尾部。
```
func AppendQuote(dst []byte, s string) []byte
func AppendQuoteToASCII(dst []byte, s string) []byte
func AppendQuoteToGraphic(dst []byte, s string) []byte
func AppendQuoteRune(dst []byte, r rune) []byte
func AppendQuoteRuneToASCII(dst []byte, r rune) []byte
func AppendQuoteRuneToGraphic(dst []byte, r rune) []byte  
```
***
