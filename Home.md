Библиотека для взаимодействия с голосом
В библиотеку будут входить:
* классы для описания запроса ru.maksimov.andrey.golos4j.api.method;
* классы для описания параметров запроса ru.maksimov.andrey.golos4j.dto.operation, ru.maksimov.andrey.golos4j.dto.param, ru.maksimov.andrey.golos4j.dto.transaction;
* классы для описания ответов запроса ru.maksimov.andrey.golos4j.dto;
* вспомогательные классы для конвертации различны объектов ru.maksimov.andrey.golos4j.util;
* подробная документация с примерами [api doc](https://onixred.github.io/golos4j/);
* примеры ru.maksimov.andrey.golos4j.example;
* возможно что-то еще.

Польза от библиотеки
* Универсальный инструмент для взаимодействия с блокчейном;
* Простота написания программ на java с взаимодействием голоса.

Как подключить библиотеку в maven
```
<repository>
	<id>golos4j-mvn-repo</id>
	<url>https://raw.github.com/onixred/golos4j/mvn-repo/</url>
	<snapshots>
	<enabled>true</enabled>
	<updatePolicy>always</updatePolicy>
	</snapshots>
</repository>
<dependency>
	<groupId>ru.maksimov.andrey</groupId>
	<artifactId>golos4j</artifactId>
	<version>0.0.6</version>
</dependency>
```

Примеры
Получить историю аккаунта onixred с 1590 два элемента (limit = 2)  
```
int id = 2;
int limit = 2;
GetAccountHistory getAccountHistory = new GetAccountHistory(id, "onixred", 1590, limit);
GetAccountHistoryDto getAccountHistoryDto = Util.executePost(getAccountHistory, GetAccountHistoryDto.class, URL_NODE);
for (Entry<Integer, AccountHistoryDto> entry : getAccountHistoryDto.getResults().entrySet()) {
	System.out.printlin("get result AccountHistoryDto key: " + entry.getKey())
	System.out.printlin("get result AccountHistoryDto value: " + entry.getValue());
}
System.out.printlin("Finish method getDynamicGlobalPropertiesDto " + getAccountHistoryDto);
```
