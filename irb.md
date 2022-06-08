# Irb || Pry

[irb include file](https://stackoverflow.com/questions/13112245/ruby-how-to-load-a-file-into-interactive-ruby-console-irb)

```terminal
[2] pry(main)> require("./app/services/service.rb")
=> true
```
Но с рельсовыми файлами так лучше не делать, т.к. много зависимостей придётся подтягивать...