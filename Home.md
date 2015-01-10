Welcome to the egit-mergetool-test wiki!

При работе с EGit часто возникают следующие проблемы:
- cannot open git-upload-pack
- cannot open git-resave-pack

Попробуем разобраться с этими проблемами.


## git-upload-pack

1. Проблема возникла при наличии локального коммита, при этом никаких изменений в удаленном репозитории небыло. Просто вызвал команду `Fetch from Upstream` из контекстного меню проекта (Вид `Git Repositories` перспективы `Git`).