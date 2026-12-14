# Java231 Web Backend

Бекенд інтернет-магазину на Java Servlets (Tomcat + MySQL + Maven).

## Основні ендпоінти
- `GET /section`, `GET /section/{slug}` — розділи та товари
- `GET /product/{slug}` — деталі товару та версій
- `GET /cart`, `POST /cart`, `PATCH /cart`, `DELETE /cart` — робота з кошиком
- `GET /cart/history`, `GET /cart/id/{id}`, `GET /cart/repeat/{id}` — історія та повторення замовлень
- `GET /storage/{file}` — видача зображень

## Збірка та тести

```bash
mvn test
mvn war:exploded
```
