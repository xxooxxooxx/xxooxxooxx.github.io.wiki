**grep 系列命令有三个，分别是 grep egrep fgrep**

grep [options] PATTERN [FILE...]  
-i 忽略大小写  
--color 显示颜色  
-v 显示没有被模式匹配到的行  
-o 只显示被模式匹配到的字符串，默认是显示被模式匹配到的行  

正则表达式：REGular EXPression, REGEXP 

**元字符：**  
+ . 匹配任意单个字符  
`grep 'r..t' file.txt`

+ \[\ ] 匹配指定范围内的任意单个字符  

+ [^ ] 匹配指定范围外的任意单个字符  

**匹配次数:**  
+ \* 匹配其前面的字符任意次  
`grep 'a*b' file.txt`

+ .\* 任意长度的任意字符  
`grep 'a.*b' file.txt`

+ \\? 匹配其前面的字符1次或0次（在基本表达式中,某些特定字符需要转义字符\\）  
`grep 'a\?b' file.txt`

+ \\{m,n\\} 匹配前面的字符至少 m 次，至多 n 次。  
`grep 'a\{1,\},b' file.txt` 匹配a最少1次最多不限  
`grep 'a\{1,3\},b' file.txt` 匹配a最少1次最多3次  

**位置锚定：**  
+ ^ 锚定行首，此字符后面的任意内容必须出现在行首  
`grep '^root' /etc/passwd`

+ $ 锚定行尾，此字符前面的任意内容必须出现在行尾  
`grep 'sh$' /etc/passwd`  
`grep '^$' /etc/config/fstab  | wc -l` 统计文件里空白行的行数