Для быстрого обновления при разработке (yaml файлов проекта, groovy операций) создайте файл **dev.yaml** в корень с содержимым:  

    pathsToSourceProjects:
      - testBe5app: /home/uuinnk/workspace/github/testBe5app/project.yaml
      - core: /home/uuinnk/workspace/github/be5/modules/core/project.yaml

Укажите правильные пути к вашему проекту и модулям.  
be5 будет следить за изменениями и перезагрузать проект.  