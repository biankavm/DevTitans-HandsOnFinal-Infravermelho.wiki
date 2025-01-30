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
O envio do dado já está sendo feito corretamente, com o resultado esperado `SEND_OK`.
![image](https://github.com/user-attachments/assets/83f92dfd-460a-4147-be3d-c63e51c4a71c)
## 2.1.2 Receber Raw Data do ESP
O dado também já está sendo recebido com sucesso. Houveram vários problemas nessa parte, devido a read_serial que não estava processando os dados corretamente. No fim, percebi que o grande problema estava no tamanho do buffer da resposta completa. As vezes, o valor do sinal era muito grande, e o buffer não conseguia suportar tudo. Aumentei o tamanho do buffer de 100 para 500 e o problema foi resolvido.

![image](https://github.com/user-attachments/assets/d8ef64eb-ad65-4d19-a824-7838758ba2b7)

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