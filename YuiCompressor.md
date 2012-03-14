[YUICompressor](http://developer.yahoo.com/yui/compressor/)可以压缩CSS和JavaScript文件，顺便还能混乱里面的符号。

相关参数可以看这里 https://github.com/yui/yuicompressor/blob/master/doc/README  ,比如多少字符之后还是换一下行啦，只压缩不混乱啦。

Springsie的showcase里用命令行简单的调用

```
java -jar yuicompressor-2.4.7.jar -o ..\src\main\webapp\static\showcase.min.css ..\src\main\webapp\static\showcase.css
```

可惜它那个批量转换一批文件的语法，在本地机器始终跑不通，只好一个个文件定义了。

[返回参考手册](http://github.com/springside/springside4/wiki/Reference)