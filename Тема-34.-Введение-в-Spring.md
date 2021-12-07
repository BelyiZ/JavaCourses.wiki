# Содержание:

1. [Создание Spring-проекта](#Создание-Spring-проекта)

# Создание Spring-проекта

1. Запускаем Intellij IDEA Community Edition с начальным экраном ![](images/spring-project-instruction/start-idea.png)
   Если при запуске среды сразу открывается проект, минуя такое окно, в верхнем меню выбираем File &rarr; Close Project.
2. Устанавливаем нужные плагины. ![](images/spring-project-instruction/install-plugins.png) Нам понадобятся следующие:
    * Gradle
    * Spring Assistant
    * Lombok Plugin
4. После установки всех плагинов перезапускаем среду разработки.
5. Создаем новый проект ![](images/spring-project-instruction/create-project.png)
6. Выбираем в левом меню Spring Assistant и нажимаем `Next` ![](images/spring-project-instruction/choose-spring.png)
7. Заполняем данные о проекте:
    * Group id - обычно совпадает с базовым пакетом проекта, например, ru.java.course
    * Artifact id - название собранного файла, например, java-courses-spring
    * Version - первая версия проекта, можно оставить без изменений
    * Project type - Gradle Project
    * Language - Java
    * Packaging - Jar
    * Java version - ваша версия Java, например, 8
    * Project name - название проекта, можно сделать равным названию артефакта
    * Project description - произвольный текст с описанием проекта
    * Package name - базовый пакет Java-проекта, можно сделать равным ID группы

Нажимаем `Next` ![](images/spring-project-instruction/project-data.png)

1. На следующем шаге выбираем модули Spring. Слева группы, посередине модули внутри выбранной группы, справа все что мы
   выбрали. В первых трех группах выбираем модули: Web, Freemarker,
   Lombok ![](images/spring-project-instruction/choose-modules.png)
1. На следующем шаге все должно подставиться автоматически, но можно что-то
   подкорректировать ![](images/spring-project-instruction/project-location.png)
1. Создаем проект. Какое-то время нужно будет подождать, пока произойдет инициализация и скачивание всех зависимостей.
   Наберитесь терпения. Если появляется вот такое окно: ![](images/spring-project-instruction/use-auto-import.png)
   ставим галочку в поле Use auto-import и нажимаем OK
1. Создаем файл как на скриншоте.

```java
package ru.course.java.controllers;

import java.net.URI;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    @GetMapping("/")
    public String helloWorld() {
        return "Hello World!";
    }
}
```

![](images/spring-project-instruction/create-controller.png)

1. Все, проект создан. Слева можно увидеть базовую структуру. ![](images/spring-project-instruction/overview.png) Справа
   на вкладке Gradle список автоматизированных задач (если этой вкладке нет - перезапустите IDEA). Запускаем задачу
   application &rarr; bootRun. Заходим в браузер и переходим на страницу http://localhost:8080. Если в верхнем левом
   углу видим "Hello world" - значит все прошло успешно, поздравляю!