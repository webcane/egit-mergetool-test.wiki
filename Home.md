Welcome to the egit-mergetool-test wiki!

При работе с EGit часто возникают следующие проблемы:
- cannot open git-upload-pack
- cannot open git-resave-pack

Попробуем разобраться с этими проблемами.


## git-upload-pack

1. Fetch from Upstream -> Pull
![git-upload-pack](https://cloud.githubusercontent.com/assets/1450943/5691708/49dc403a-98e5-11e4-99ae-275b743e9bf5.png)
 * **Когда проблема возникала?**
 * Проблема возникла при наличии локального коммита, при этом никаких изменений в удаленном репозитории не было. Просто вызвал команду `Fetch from Upstream` из контекстного меню проекта (Вид `Git Repositories` перспективы `Git`).

 * **В чем была проблема?**
 * Точно установить в чем была проблема не удалось. Но есть предположение что дело в модеме (не все окна открываются и пр.)

 * **Как удалось побороть?**
   - перегрузка модема
   - сделал `Clean..` а потом просто `Pull`
   - после этого `Fetch from Upstream` тоже словился