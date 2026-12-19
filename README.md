# Домашнее задание к занятию «Расширенные возможности SQL» — Дамс Екатерина

## Задание 1

Одним запросом получить информацию о магазине, в котором обслуживается более 300 покупателей: фамилию и имя сотрудника, город нахождения магазина и количество пользователей.

```sql
SELECT
    CONCAT(s.last_name, ' ', s.first_name) AS staff_name,
    c.city,
    COUNT(cu.customer_id) AS customer_count
FROM store AS st
JOIN staff AS s ON st.manager_staff_id = s.staff_id
JOIN address AS a ON st.address_id = a.address_id
JOIN city AS c ON a.city_id = c.city_id
JOIN customer AS cu ON st.store_id = cu.store_id
GROUP BY st.store_id, s.last_name, s.first_name, c.city
HAVING COUNT(cu.customer_id) > 300;
```

## Задание 2

Получить количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

```sql
SELECT COUNT(*) AS film_count
FROM film
WHERE length > (
    SELECT AVG(length)
    FROM film
);
```

## Задание 3

Получить месяц с наибольшей суммой платежей и количество аренд за этот месяц.

```sql
WITH monthly_payments AS (
    SELECT
        DATE_TRUNC('month', payment_date)::date AS month,
        SUM(amount) AS total_amount
    FROM payment
    GROUP BY DATE_TRUNC('month', payment_date)
    ORDER BY total_amount DESC
    LIMIT 1
),
monthly_rentals AS (
    SELECT
        DATE_TRUNC('month', rental_date)::date AS month,
        COUNT(*) AS rental_count
    FROM rental
    GROUP BY DATE_TRUNC('month', rental_date)
)
SELECT
    TO_CHAR(mp.month, 'YYYY-MM') AS payment_month,
    mp.total_amount,
    COALESCE(mr.rental_count, 0) AS rental_count
FROM monthly_payments AS mp
LEFT JOIN monthly_rentals AS mr ON mp.month = mr.month;
```

## Задание 4*

Посчитать количество продаж каждого продавца и добавить вычисляемую колонку «Премия» («Да», если продаж больше 8000, иначе «Нет»).

```sql
SELECT
    s.staff_id,
    CONCAT(s.last_name, ' ', s.first_name) AS staff_name,
    COUNT(p.payment_id) AS sales_count,
    CASE
        WHEN COUNT(p.payment_id) > 8000 THEN 'Да'
        ELSE 'Нет'
    END AS "Премия"
FROM staff AS s
LEFT JOIN payment AS p ON s.staff_id = p.staff_id
GROUP BY s.staff_id, s.last_name, s.first_name
ORDER BY s.staff_id;
```

## Задание 5*

Найти фильмы, которые ни разу не брали в аренду.

```sql
SELECT
    f.film_id,
    f.title
FROM film AS f
WHERE NOT EXISTS (
    SELECT 1
    FROM inventory AS i
    JOIN rental AS r ON i.inventory_id = r.inventory_id
    WHERE i.film_id = f.film_id
)
ORDER BY f.film_id;
```
