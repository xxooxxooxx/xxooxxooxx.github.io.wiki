**grep 系列命令有三个，分别是 grep egrep fgrep**

grep [options] PATTERN [FILE...]
-i 忽略大小写  
--color 显示颜色  
-v 显示没有被模式匹配到的行  
-o 只显示被模式匹配到的字符串，默认是显示被模式匹配到的行  

正则表达式：REGular EXPression, REGEXP 

元字符：

. 匹配任意单个字符  
`grep 'r..t' /etc/passwd`

字符个数:

\* 匹配其前面的字符任意次  
比如a\*b
