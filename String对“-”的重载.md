1.String s = "a" + "b"，编译器会进行常量折叠(因为两个都是编译期常量，编译期可知)，即变成String s = "ab"

2.对于能够进行优化的(String s = "a" + 变量 等)用StringBuilder的append()方法替代，最后调用toString()方法(底层就是一个new String())