

Primeiramente foi Descarregado o driver padrão do ESP32 (CP2102) para garantir que o driver padrão (geralmente cp210x) não interfira com nosso driver customizado, utilizamos os seguintes comandos:

`# Verificar se o driver padrão está carregado
lsmod | grep cp210x

# Descarregar o driver padrão do sistema
sudo rmmod cp210x`

Identificando os IDs do dispositivo SmartLamp (Vendor ID e Product ID)
Com o ESP32 conectado ao notebook via cabo USB, usamos o seguinte comando:

Com o ESP32 conectado ao notebook via cabo USB, usamos o seguinte comando:

`lsusb`

A saída foi algo como:

Bus 001 Device 003: ID 10c4:ea60 Silicon Labs CP210x UART Bridge #Trocar pelo do arduino ou esp32

Dessa forma, identificamos:

Vendor ID: 0x10c4
Product ID: 0xea60