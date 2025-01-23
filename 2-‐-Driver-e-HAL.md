Equipe:
Bianka, José e Mateus Pantoja

# 2.1 Driver mínimo

O Driver Mínimo foi criado com base no primeiro HandsOn, do smartlamp. Nós definimos que os comandos que serão chamados para alterar o valor do sinal e ler o valor do sinal serão **GET_SIG** e **SET_SIG**. As seguintes funções foram definidas:

- **usb_probe**: Identifica que o dispositivo foi conectado e seta o valor inicial do sinal como 0.
- **usb_disconnect**: Identifica que o dispositivo foi desconectado.
- **usb_send_cmd**: Envia comandos para a USB e obtém as respostas.
- **attr_show**: Lê o valor atual do sinal.
- **attr_store**: Seta o valor atual do sinal.
- **usb_write_serial**: Envia comando para a porta serial.
- **usb_read_serial**: Lê resposta da porta serial.

## 2.1.1 Enviar Raw Data para o ESP
O envio do RAW_DATA no esp32 ocorre ao enviar um comando do tipo `freq,500,1000,1500`, de modo que temos:
![image](https://github.com/user-attachments/assets/9ff356d1-0161-4bd9-9fb4-177d14b3119f)

Dessa forma, o comando SEND_freq é enviado ao firmware, e ele responde com SEND_OK, seguindo a lógica proposta.
## 2.1.2 Receber Raw Data do ESP
O recebimento do dado está encaminhado, é possível observar na imagem abaixo que o esp já consegue receber os comandos, pois ao executar o cat do sysfs, temos o led do emissor acendendo:

![4940976479953596017](https://github.com/user-attachments/assets/2af39221-cf99-4db0-a2a1-7b9a9348ba87)

Essa etapa ainda sofre com alguns problemas de tempo de execução, que será resolvido nas próximas semanas.

## 2.1.3 Criar Diretórios no SYS fs
- Os dados estão sendo salvos no sysfs: 

![image](https://github.com/user-attachments/assets/5a2cf75d-9fb5-4f92-9387-af4a36a80019)

## 2.1.4 Integrar Driver->ESP

# 2.2 Descobrir qual HAL responsável pelo IR 

# 2.3 Implementar/Adequar a Lib que interage com Driver
## 2.3.1 Add Funcionalidade acesso Driver
## 2.3.2 App Client (C/C++) para conversar com a Lib->Driver

# 2.4 Implementar/Adequar a HAL
## 2.4.1 Implementar código da HAL (aild/haidl, .cpp e .h)
## 2.4.2 Implementar Serviço (.rc, VINTF e Matriz de Compatibilidade).
## 2.4.3 Integrar HAL->Lib->Driver