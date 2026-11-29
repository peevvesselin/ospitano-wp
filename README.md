# OSPITANO Booking for WordPress

GPL-2.0-or-later. Thin connector that embeds the OSPITANO booking form (`<ospitano-booking>`) on a WordPress site.
All booking logic lives in the OSPITANO platform; this plugin holds no prices, availability or guest data.

- Block "OSPITANO Booking" and shortcode `[ospitano_booking hotel="code" lang="bg"]`
- Settings → OSPITANO Booking: hotel code, language (auto follows WPML/Polylang/site locale), button colour, platform URL
- Text domain `ospitano-booking`, WordPress.org-style `readme.txt`

Build a release zip: `git archive --prefix=ospitano-booking/ -o ospitano-booking.zip HEAD`.

## Страници на стаите

Страниците на стаите са тип публикация `ospitano_room` (адрес `/accommodation/<стая>/`), а удобствата са `ospitano_room_amenity`.
Под текста на всяка страница се показва кутията на OSPITANO: цена „от“, календар на свободните дни и резервация.
Търсене, резултати и плащане: шорткодове `[ospitano_search]`, `[ospitano_results]`, `[ospitano_checkout]`, `[ospitano_rooms]`.

## SPA

Шорткод `[ospitano_spa]` показва записване за масаж, сауна и други услуги с час. Услугите се настройват в админа на OSPITANO (Услуги → „Записване с час“).
