# BPM
* [Camunda BPM](https://camunda.com/)
  * [Docs API](https://docs.camunda.org/manual/latest/reference/rest/)
  * [Теория + практика](https://www.youtube.com/playlist?list=PLmLqPF63bMozWwyXeyclGi48kxbFcDBFL) плейлист
  * [Применение camunda для оркестрации микросервисов](https://www.youtube.com/watch?v=ms7vHUmqKlQ)
  * [Настройка свойств процесса в Camunda Modeler](https://askit.ru/camunda_process_properties/)
* [Zeebe](https://stage.zeebe.io/)
  * [Zeebe и Camunda: сравниваем известные BPM-системы под высокими нагрузками](https://habr.com/ru/company/raiffeisenbank/blog/594117/)
  * [Выступает DMN, дирижирует ZeeBe: как использовать бизнес-правила в микросервисах](https://habr.com/ru/company/raiffeisenbank/blog/545492/)
* [Kogito](https://kogito.kie.org/)
* [Drools](https://www.drools.org/)
***
# Camunda BPM
## REST API
### through Curl
Deployment:
```shell
curl -X POST -F deployment-name=_NAME_ -F filename=@/path/to/file URL
```
***