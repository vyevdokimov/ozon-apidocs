---
date: 2026-06-23
url: https://dev.ozon.ru/news/775-Izmeneniia-v-Ozon-API-dobavlenie-kornevogo-sertifikata-UTs-Ozon/
ozon_news_id: 775
title: Изменения в Ozon API: добавление корневого сертификата УЦ Ozon
endpoints: []
---

# Изменения в Ozon API: добавление корневого сертификата УЦ Ozon
Информируем вас о предстоящем техническом обновлении инфраструктуры безопасности Ozon. Мы меняем текущий корневой удостоверяющий центр (УЦ) для TLS/SSL сертификатов с GlobalSign на Harica.

Это обновление критически важно для обеспечения стабильной работы ваших интеграций, включая Seller API, Performance API и другие публичные API Ozon.

Если ваша инфраструктура или клиентские библиотеки для HTTP-запросов используют «жестко зашитые» (hardcoded) списки доверенных сертификатов или не обновляют системное хранилище автоматически, возможны сбои при установке соединения (ошибки вида certificate verify failed или unable to get local issuer certificate).

Что необходимо предпринять
Проверка конфигурации: Убедитесь, что вы не используете фиксированный ca-bundle, который требует ручного обновления.
Обновление хранилища: Обновить ваше системное хранилище сертификатов, либо обеспечить настройку доверия к системному хранилищу операционной системы (в большинстве актуальных сред и языков это поддерживается по умолчанию).
Ручное добавление: Если вы используете кастомный ca-bundle, добавьте в него корневой сертификат Harica. Вы можете скачать его по ссылке.

Рекомендуем запланировать проверку ваших интеграций заранее.

EN

We are preparing to update the Root Certificate Authority used for our servers' TLS/SSL certificates. As part of the scheduled maintenance, we are switching from GlobalSign to Harica in the near future.

This update is critical to ensure stable operation of your integrations, including the Seller API, Performance API, and other public Ozon APIs.

If your infrastructure or client libraries for HTTP requests use hardcoded lists of trusted certificates or do not update the system storage automatically, failures may occur during connection setup (errors "certificate verify failed" or "unable to get local issuer certificate").

What needs to be done

Configuration check. Make sure you are not using a fixed ca-bundle that requires manual update.
Storage update. Update your system certificate storage, or enable trust configuration for the operating system storage (supported by default in most current environments and languages).
Manual adding. If you use a custom CA list, add the Harica Root Certificate to ensure uninterrupted integration performance.

We recommend scheduling a check of your integrations in advance.

CN

针对开发人员的信息

我们正在准备更新用于服务器TLS/SSL证书的根认证中心。作为计划内维护的一部分，我们将在不久的将来从GlobalSign切换到Harica。

此次更新对于确保您的集成稳定运行至关重要，包括Seller API、Performance API和其他Ozon公开API。

如果您的基础设施或用于HTTP请求的客户端库使用了“硬编码（hardcoded）”的受信任证书列表，或者无法自动更新系统证书存储，则可能会在建立连接时出现错误（错误类型certificate verify failed或unable to get local issuer certificate）。

需要采取的措施

检查配置。 请确保您不使用需要手动更新的固定CA-bundle。
更新存储。 更新您的系统证书存储，或配置对操作系统证书存储的信任（当前大多数环境和语言默认支持此设置）。
手动添加。 如果您使用自己的CA列表，请添加Harica根证书以确保集成正常运行。

建议您提前计划验证您的集成。

TR

Geliştiriciler için bilgi

Sunucularımızın TLS/SSL sertifikalarında kullanılan kök sertifika otoritesini (ESHS) güncellmeye hazırlanıyoruz. Planlı çalışmalar kapsamında yakın zamanda GlobalSign altyapısından Harica altyapısına geçeceğiz.

Bu güncelleme, Seller API, Performance API ve diğer Ozon genel API'leri dâhil olmak üzere entegrasyonlarınızın kesintisiz çalışması açısından kritik öneme sahiptir.

Altyapınız veya HTTP istekleri için kullandığınız istemci kütüphaneleri "sabit tanımlanmış" (hardcoded) güvenilir sertifika listeleri kullanıyorsa ya da sistem sertifika deposunu otomatik olarak güncellemiyorsa bağlantı kurulurken hata oluşabilir (certificate verify failed veya unable to get local issuer certificate gibi hatalar).

Yapılması gerekenler

Yapılandırmayı kontrol edin. Manuel güncelleme gerektiren sabit bir ca-bundle kullanmadığınızdan emin olun.
Sertifika deposunu güncelleyin. Sistem sertifika deponuzu güncelleyin veya işletim sisteminin sistem sertifika deposuna güvenecek şekilde yapılandırıldığından emin olun (çoğu güncel platform ve programlama dili bunu varsayılan olarak desteklemektedir).
Manuel olarak ekleyin. Kendi Sertifika Otoritesi listenizi kullanıyorsanız entegrasyonların kesintisiz çalışmasını sağlamak için Harica kök sertifikasını ekleyin.

Entegrasyonlarınızı önceden kontrol etmenizi tavsiye ederiz.
