Етапи налаштування:

1. Створюємо файл **/etc/iptables.up.rules** . 
Заповнюємо його з файлу iptables.up.rules репозиторія

2. Для прийняття налаштувань конфігурацією виконуємо
### `/sbin/iptables-restore < /etc/iptables.up.rules`

3. Для автоматичного прийняття конфігурації при активації мережевого інтерфейсу команда:
### `echo -e '#!/bin/bash \n/sbin/iptables-restore < /etc/iptables.up.rules' > /etc/network/if-pre-up.d/iptables && chmod +x /etc/network/if-pre-up.d/iptables`
