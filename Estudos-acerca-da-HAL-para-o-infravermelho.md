# Exemplos de USO
O exemplo mais comum do uso led infravermelho pode ser encontrado nos celulares da Xiaomi/Redmi.

# Verificando serviço de IR no Redmi.
Conseguimos verificar que o Redmi possui um serviço de IR disponibilizado.
![image](https://github.com/user-attachments/assets/d7556fec-144d-4784-90de-5fb27275af36)

Conseguimos verificar que existe o `android.hardware.IConsumerIrService` presente no Device Redmi.

Pesquisando a Hal e o serviço no Android Code Search, encontramos a pasta relacionada a hal e serviço:
https://cs.android.com/android/platform/superproject/+/android-12.0.0_r3:hardware/interfaces/ir/ 

A partir daí devemos verificar como o código `ConsumerIr.cpp` acessa as funções referentes ao Hardware.