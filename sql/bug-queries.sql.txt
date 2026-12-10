-- BUG-ORDER-001: Created order details aren't correct in user account orders page
SELECT  o.id, o."createdAt",
  o."subtotal",
  o."deliveryFee",
  o."totalPrice",
  i."productName",
  i."unitPrice",
  i."quantity",
  s."price"         AS "productPrice",
  s."discountPrice" AS "productDiscountPrice"
FROM "Order" AS o
JOIN "OrderItem" AS i ON i."orderId" = o.id
LEFT JOIN "Scooter" AS s ON s.id = i."scooterId"
WHERE o."userId" = '99c8ef46-5f78-4056-a37d-c6d72ace5a93'
ORDER BY o."createdAt" DESC;

-- BUG-REG-001: Registration with the existent email in uppercase creates new account.
SELECT id, email, "createdAt"
FROM "User"
WHERE LOWER(email) = LOWER('luka1@example.com');


-- BUG-ORDER-003: User can't buy  spare parts (checking if order was created, check if that product was in stock)
SELECT COUNT(*) FROM "Order";

SELECT * FROM "SparePart" WHERE id = '4d143724-4e61-40ea-bf91-9f26e389dd7c';


-- BUG-NAV-001: Incorrect product discount value in percentages, on some product cards
SELECT id, name, price, "discountPrice",
  ROUND((price - "discountPrice") / price * 100) AS "expectedPercent"
FROM "Scooter"
WHERE "discountPrice" IS NOT NULL;


-- BUG-ORDER-001: Orders where the stored price isn't the discounted price 
SELECT o.id, i."productName", i."unitPrice",
       s.price, s."discountPrice"
FROM "Order" o
JOIN "OrderItem" i ON i."orderId" = o.id
JOIN "Scooter" s ON s.id = i."scooterId"
WHERE s."discountPrice" IS NOT NULL
  AND i."unitPrice" <> s."discountPrice";


-- Order totals that don't add up (integrity check)
SELECT o.id, o.subtotal, o."deliveryFee", o."totalPrice",
       SUM(i."unitPrice" * i.quantity) AS items_total
FROM "Order" o
JOIN "OrderItem" i ON i."orderId" = o.id
GROUP BY o.id
HAVING SUM(i."unitPrice" * i.quantity) <> o.subtotal
    OR o.subtotal + o."deliveryFee" <> o."totalPrice";

-- BUG-ORDER-002: Orders whose delivery fee doesn't match the fee for the real (discounted) subtotal
SELECT o.id, o.subtotal, o."deliveryFee",
       SUM(COALESCE(s."discountPrice", s.price) * i.quantity) AS expected_subtotal
FROM "Order" o
JOIN "OrderItem" i ON i."orderId" = o.id
JOIN "Scooter" s ON s.id = i."scooterId"
WHERE o.delivery = 'DELIVERY'
GROUP BY o.id
HAVING SUM(COALESCE(s."discountPrice", s.price) * i.quantity) < 1500
   AND o."deliveryFee" <> 50;


-- BUG-REG-001: Duplicate emails ignoring case ()

SELECT LOWER(email) AS normalized_email, COUNT(*) AS accounts
FROM "User"
GROUP BY LOWER(email)
HAVING COUNT(*) > 1;

-- Invalid discounts (data validation)

SELECT id, name, price, "discountPrice"
FROM "Scooter"
WHERE "discountPrice" IS NOT NULL
  AND ("discountPrice" >= price OR "discountPrice" <= 0);

-- Top spenders (aggregation + JOIN + ORDER BY)

SELECT u.email, COUNT(o.id) AS orders, SUM(o."totalPrice") AS spent
FROM "User" u
JOIN "Order" o ON o."userId" = u.id
GROUP BY u.email
ORDER BY spent DESC


LIMIT 5;
