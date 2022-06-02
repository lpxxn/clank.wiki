clank has many built-in template functions
`{{ RandInt32 }}` is a template func, you can use it to generate random int32 value    
`{{ RandInt64 }}` is a template func, you can use it to generate random int64 value   
`{{ RandString 3 10 }}` is a template func, you can use it to generate random string value   
`{{ RandFixLenString 3 }}` is a template func, you can use it to generate random fixed length string value    
`{{ RandInt32Slice 5 }}` you can use it to generate fix length int32 slice    
`{{ RandInt64Slice 5 }}` you can use it to generate fix length int64 slice    
`{{ Add 1 2}}`  add two number    
`{{ Now }}` is a template func, you can use it to generate current time eg: 2006-01-02T15:04:05Z07:00"    
`{{ NowDate }}` is a template func, you can use it to generate current date eg: 2006-01-02    
`{{ ToLower "ABC" }}` convert string to lower case    
`{{ ToUpper "abc" }}` convert string to upper case    
`{{ Replace "a" "b" "aaaa" }}` replace method can replace string content    

clank will replace template functions automatically, if it is a string type, you need to add quotes outside of template functions, for example, `"name":"{{RandString 3 10}}"`