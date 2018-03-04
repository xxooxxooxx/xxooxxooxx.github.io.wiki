### while [  0  ] 为什么返回真
Linux Bash 下 0 为 true 非 0 为 false（和c语言是相反的），while [ 0 ] 或者 while [ 1 ] 他们的返回结果都为真，因为[ 0 ] 中的的 0 是一个字符，[ ] 等价于 test 命令，test 0 含义是测试字符 0 是否为空，不为空返回 true 。test 0 的执行结果返回为 0，而 0 为 true。 正确的写法应该使用 true false 命令
```
while true   
while false
```
当然也可以使用[ ]，来返回假
```
while [  ]
while [ "" ]
```
验证一下
```
root@debian:~# [ ]
root@debian:~# echo $?
1
root@debian:~# [ "" ]
root@debian:~# echo $?
1
root@debian:~# true
root@debian:~# echo $?
0
root@debian:~# false
root@debian:~# echo $?
1
root@debian:~# test
root@debian:~# echo $?
1
root@debian:~# test 0
root@debian:~# echo $?
0
```
[Unix Boolean Operators ( &&, -a, ||, -o )](https://stackoverflow.com/questions/20449680/unix-boolean-operators-a-o)