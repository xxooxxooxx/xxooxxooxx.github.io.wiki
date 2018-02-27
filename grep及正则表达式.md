**系列命令有三个，分别是 grep egrep fgrep**

grep [options] PATTERN [FILE...]  
-i 忽略大小写  
--color 显示颜色  
-v 显示没有被模式匹配到的行  
-o 只显示被模式匹配到的字符串，默认是显示被模式匹配到的行  

**基本正则表达式：REGular EXPression, REGEXP**  

**单个字符：**  
+ . 匹配任意单个字符  
`grep 'r..t' file.txt`

+ [  ] 匹配指定范围内的任意单个字符  

+ [^ ] 匹配指定范围外的任意单个字符，即取反

+ 字符集  
[:digit:] 匹配任意一个数字，等价于0-9  
[:lower:] 匹配任意一个小写字母，等价于 a-z  
[:upper:] 匹配任意一个大写字母，等价于 A-Z  
[:punct:] 匹配一个标点符号  
[:space:] 匹配一个空白字符，包括空格、tab、换行、分页符  
[:alpha:] 匹配任意一个字母，等价于 A-Za-z  
[:alnum:] 匹配任意一个字母或者数字，等价于 A-Za-z0-9  

**匹配次数:**  
+ \* 匹配其前面的字符任意次  
`grep 'a*b' file.txt`  
`grep 'a.*b' file.txt` 任意长度的任意字符

+ \\? 匹配其前面的字符 1 次或 0 次（在基本表达式中,某些特定字符需要转义字符\\）  
`grep 'a\?b' file.txt`

+ \\{m,n\\} 匹配前面的字符至少 m 次，至多 n 次。  
`grep 'a\{2\}b' file.txt` 匹配 a 2 次  
`grep 'a\{1,\}b' file.txt` 匹配 a 最少 1 次，最多不限  
`grep 'a\{1,3\}b' file.txt` 匹配 a 最少 1 次，最多 3 次  

**位置锚定：**  
+ ^ 锚定行首，此字符后面的任意内容必须出现在行首  
`grep '^root' /etc/passwd`

+ $ 锚定行尾，此字符前面的任意内容必须出现在行尾  
`grep 'sh$' /etc/passwd`  
`grep '^$' /etc/config/fstab  | wc -l` 统计文件里空白行的行数

+ \\< 或者 \\b 锚定词首，其后面的任意字符必须做为单词首部出现  
\\> 或者 \\b 锚定词尾，其前面的任意字符必须做为单词尾部出现  
`grep '\<root' /etc/passwd`   
`grep 'root\>' /etc/passwd`  
`grep '\broot\b' /etc/passwd` 或者 `grep '\<root\>' /etc/passwd`

**分组及后向引用：**   
+ \\( \\)  分组，可以嵌套  
`grep '\(ab\)\{1,\}' file`  匹配ab最少出现1次  

+ \\1  \\2  \\3  ... 后向引用  
\1 第一个左括号以及与之对应的右括号所包括的所有内容  
\2 第二个左括号以及与之对应的右括号所包括的所有内容  
...  
`grep '\(a.b\)\.\1' file` 匹配axb.axb  
注， a.b 中的.为任意一个字符，引用 \1 时，引入的为第一次 a.b 匹配的字符分组。  
比如 a.b 第一次匹配到的为 a9b 那么\1 匹配的也为 a9b ，其它字符，比如 a8b 不会匹配。

**列子：**  
+ `grep "[[:digit:]]$" file.txt` 匹配以数字结尾的行  