Equipe:
Bianka e Mateus Pantoja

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
- Driver enviando comandos para o firmware emitir:
![dev-driver](https://github.com/user-attachments/assets/c20b2f44-f112-4373-bea2-3b4abcdc784c)

# 2.2 Descobrir qual HAL responsável pelo IR 
Para encontrar a implementação da HAL ConsumerIr, iniciei analisando dispositivos que já possuem suporte para essa funcionalidade. Um dos fabricantes que implementam esse recurso é a Xiaomi, cujos dispositivos utilizam um transmissor de infravermelho para enviar sinais compatíveis com diversos aparelhos eletrônicos.

A primeira abordagem foi investigar os arquivos do sistema presentes nos dispositivos Xiaomi que possuem essa funcionalidade, buscando por implementações específicas da HAL ConsumerIr. Durante essa análise, observei os serviços que eram usados ao executar apps que implementavam controles remotos.

Com as informações de serviços e arquivos comentários nos arquivos, realizei
uma analise do código-fonte do AOSP (Android Open Source Project) para verificar como essa HAL está estruturada. Além disso, utilizei a ferramenta Android Code Search para localizar implementações relevantes e entender como essa HAL era referenciada dentro do código-fonte.
## 2.2.1 Localizando a HAL no AOSP
No AOSP, a HAL ConsumerIr está definida dentro da estrutura das interfaces de hardware. Para encontrá-la, naveguei até os seguintes diretórios:

`hardware/interfaces/consumerir/`

Dentro desse diretório, encontrei a interface HIDL correspondente à ConsumerIr, que define os métodos essenciais para a comunicação entre o framework Android e o driver de hardware responsável pela transmissão de sinais infravermelhos.

Além disso, no Android 11 em diante, muitas implementações migraram para o AIDL, sendo necessário verificar:

`hardware/interfaces/consumerir/`

## 2.2.2 Libs que conversa com Driver
A libhardware é uma biblioteca central na arquitetura do Android que reúne as interfaces de comunicação com o hardware. Ela fornece um conjunto de APIs que permitem que o sistema operacional e as aplicações interajam com os dispositivos físicos, sem precisar conhecer detalhes específicos de cada implementação de hardware.

Dentro dessa biblioteca, o arquivo consumerir.h define a interface (ou API) para dispositivos de infravermelho (Consumer IR). Esse header especifica funções e estruturas que possibilitam o controle, por exemplo, do envio de sinais IR para controlar equipamentos.

O HAL ConsumerIr (Hardware Abstraction Layer para Consumer IR) é a camada que implementa essa interface definida em consumerir.h. Ou seja, a partir da especificação contida no header, o HAL é responsável por fazer a ponte entre as chamadas feitas pelo sistema (ou aplicações) e a implementação concreta no hardware do dispositivo. Dessa forma, a padronização da API permite que, independentemente das diferenças entre os hardwares, as aplicações consigam operar com o infravermelho de maneira uniforme.

## 2.2.3 Interação Hal e Framework

No ecossistema Android, a comunicação entre a camada de abstração de hardware (HAL) e o framework é fundamental para garantir que as funcionalidades dos dispositivos sejam acessíveis de forma padronizada e independente das particularidades do hardware. No caso dos dispositivos de infravermelho (Consumer IR), essa interação é realizada principalmente por meio do ConsumerIrService e do ConsumerIrManager.

### **ConsumerIrManager**
**O que é:**
Trata-se da API exposta para os aplicativos Android, permitindo o acesso às funcionalidades de infravermelho de forma simples e segura.

**Função:**

Fornece métodos de alto nível para que os desenvolvedores possam solicitar o envio de sinais IR.
Atua como uma interface cliente, abstraindo os detalhes complexos da comunicação com o hardware.
Encaminha as solicitações dos aplicativos para o serviço responsável por intermediar a comunicação com a HAL.

### **ConsumerIrService**

**O que é:**
É um serviço do sistema, geralmente executado dentro do system_server, que gerencia as operações de infravermelho.

**Função:**

Recebe e processa as requisições vindas do ConsumerIrManager via Binder IPC.
Realiza verificações e gerencia o estado do hardware IR.
Encaminha as operações solicitadas para a HAL específica de Consumer IR, que implementa a funcionalidade de acordo com as especificações definidas (por exemplo, no arquivo consumerir.h).

 
# 2.3 Implementar/Adequar a Lib que interage com Driver
Por padrão, a lib usado pela hal faz uma demostração de como seria transmitir o sinal IR, e implementa somente a transmissão.
Cogido do transmit: 

``` 
static int consumerir_transmit(struct consumerir_device *dev __unused,
   int carrier_freq, const int pattern[], int pattern_len)
{
    int total_time = 0;
    long i;

    for (i = 0; i < pattern_len; i++)
        total_time += pattern[i];

    /* simulate the time spent transmitting by sleeping */
    ALOGD("transmit for %d uS at %d Hz", total_time, carrier_freq);
    usleep(total_time);

    return 0;
}

```
Para a necessidade do projeto foi adicionado ao **consumerir.h** um ponteiro para uma nova função, chamada de **read**:
```
typedef struct consumerir_device {
     
     [...]

     /*
     * (*read)() is called to read an IR pattern received by the device.
     *
     * The function should fill the buffer with the received IR pattern, 
     * alternating series of carrier on and off periods measured in 
     * microseconds.
     *
     * returns: the number of entries in the pattern array on success. 
     * A negative error code on error.
     */
    int (*read)(struct consumerir_device *dev, int **pattern);

    /* Reserved for future use. Must be NULL. */
    void* reserved[8 - 4];
} consumerir_device_t;

#endif /* ANDROID_INCLUDE_HARDWARE_CONSUMERIR_H */

```

Logo, se fez necessário adicionar uma nova função de leitura no consumerir.c:
```
static int consumerir_read(struct consumerir_device *dev __unused, int **pattern) {
    ALOGD("Iniciando leitura do padrão IR...");

    if (pattern == NULL) {
        ALOGE("Parâmetro inválido: ponteiro NULL fornecido.");
        return -EINVAL;
    }

    int *recv = NULL;
    int length = 0;

    // Chama a função para ler os dados do arquivo
    if (read_smartinfrared(&recv, &length) != 0) {
        ALOGE("Falha ao ler o padrão IR do dispositivo.");
        return -EIO;
    }

    *pattern = recv; // Retorna o buffer alocado

    ALOGD("Leitura concluída: %d entradas lidas.", length);
    return length; // Retorna o número de entradas lidas
}
```
Definido o ponteiro criado no consumerir.h, fazendo ele apontar para a nova função consumer_read:

```
static int consumerir_open(const hw_module_t* module, const char* name,
        hw_device_t** device)
{
    [...]
    dev->transmit = consumerir_transmit;
    dev->get_num_carrier_freqs = consumerir_get_num_carrier_freqs;
    dev->get_carrier_freqs = consumerir_get_carrier_freqs;
    dev->read = consumerir_read; // nova implementação
    *device = (hw_device_t*) dev;
    return 0;
```
FILE_PATH: Define o caminho do arquivo onde os dados serão armazenados.
write_smartinfrared:
* Abre o arquivo para escrita.
* Escreve cada elemento do array (padrão IR) no arquivo, separando-os por espaço.
* Fecha o arquivo e retorna sucesso ou erro.

read_smartinfrared:
* Abre o arquivo para leitura.
* Lê os números inteiros, alocando memória dinamicamente para armazená-los.
* Fecha o arquivo, retorna o buffer preenchido e o número de valores lidos, ou um código de erro se algo der errado.

```
#define FILE_PATH "/data/vendor/hardware/pattern"

static int write_smartinfrared(const int pattern_to_write[], int length){
   
    FILE *file = fopen(FILE_PATH, "w");

    if (file == NULL) {
        ALOGE("Erro ao abrir arquivo para escrita");
        ALOGE("Código de erro: %d (%s)\n", errno, strerror(errno));
        return -1;
    }

    for (int i = 0; i < length; i++) {
        if (fprintf(file, "%d ", pattern_to_write[i]) < 0) {
            ALOGE("Erro ao escrever no arquivo");
            fclose(file);
            return -1;
        }
    }

    fclose(file);
    ALOGD("Escrita realizada com sucesso.\n");
    return 0;
}

static int read_smartinfrared(int** recv, int* length){
    
    FILE *file = fopen(FILE_PATH, "r");
    
    if (file == NULL) {
        ALOGE("Erro ao abrir arquivo para leitura");
        return -1;
    }

    int *buffer = NULL;
    int value, count = 0;

    // Ler números do arquivo
    while (fscanf(file, "%d", &value) == 1) {
        int *temp = realloc(buffer, (count + 1) * sizeof(int));
        if (temp == NULL) {
            ALOGE("Erro ao alocar memória");
            free(buffer);
            fclose(file);
            return -1;
        }
        buffer = temp;
        buffer[count++] = value;
    }

    fclose(file);

    *recv = buffer;
    *length = count;

    ALOGD("Leitura realizada com sucesso. Valores lidos: %d\n", count);
    return 0;
}
```
# 2.4 Implementar/Adequar a HAL
A hal por padrão não implementa o método de recebimento. O mesmo foi adicionado em toda stack da hal COnsumerIr. COmeçãndo pela Interface:
```
interface IConsumerIr {
    /**
     * Enumerates which frequencies the IR transmitter supports.
     *
     * @return - an array of all supported frequency ranges.
     */
    ConsumerIrFreqRange[] getCarrierFreqs();

    /**
     * Sends an IR pattern at a given frequency in HZ.
     * This call must return when the transmit is complete or encounters an error.
     *
     * @param carrierFreq - Frequency of the transmission in HZ.
     *
     * @param pattern - Alternating series of on and off periods measured in
     * microseconds. The carrier should be turned off at the end of a transmit
     * even if there are an odd number of entries in the pattern array.
     *
     * @throws EX_UNSUPPORTED_OPERATION when the frequency is not supported.
     */
    void transmit(in int carrierFreqHz, in int[] pattern);

    int[] receivePattern();
}

```

Assim como no serviço que Implementa o Service System. O arquivo modificado foi o main.cpp:
```
class ConsumerIr : public BnConsumerIr {
  public:
    ConsumerIr();
  private:
    ::ndk::ScopedAStatus getCarrierFreqs(std::vector<ConsumerIrFreqRange>* _aidl_return) override;
    ::ndk::ScopedAStatus transmit(int32_t in_carrierFreqHz,
                                  const std::vector<int32_t>& in_pattern) override;
    ::ndk::ScopedAStatus receivePattern(std::vector<int32_t>* _aidl_return) override;
    consumerir_device_t *mDevice = nullptr;
};

[...]

::ndk::ScopedAStatus ConsumerIr::receivePattern(std::vector<int32_t>* _aidl_return) {

    int32_t* pattern = nullptr;  // Ponteiro para armazenar o padrão recebido
    int32_t length = 0;          // Comprimento do padrão

    // Chamar a função de leitura da HAL
    length = mDevice->read(mDevice, &pattern);
    if (length < 0) {
        ALOGE("Failed to read IR pattern, error code: %d", length);
        return ::ndk::ScopedAStatus::fromExceptionCode(EX_TRANSACTION_FAILED);
    }

    // Converter o padrão recebido para std::vector<int32_t>
    _aidl_return->clear();
    for (int i = 0; i < length; i++) {
        _aidl_return->push_back(static_cast<int32_t>(pattern[i]));
    }

    // Liberar a memória alocada pelo consumerir_read
    free(pattern);

    return ::ndk::ScopedAStatus::ok();
}

[...]
```
# 2.5 Implementar/Adequar Framework Service.
Enquanto o padrão AOSP para o serviço Consumer IR oferece métodos para transmitir sinais (como o transmit()) e para obter as faixas de frequência suportadas (como o getCarrierFrequencies()), ele não inclui, originalmente, uma funcionalidade para receber padrões IR. Esse método adicional permite que o serviço também capture um padrão IR, retornando-o como um array de inteiros, ampliando as capacidades do serviço além do que é previsto pelo AOSP.

```
public class ConsumerIrService extends IConsumerIrService.Stub {
    private static final String TAG = "ConsumerIrService";
    
    [...]
    
    @Override
    @EnforcePermission(TRANSMIT_IR)
    public int[] receive() {
        super.receive_enforcePermission();

        throwIfNoIrEmitter();

        synchronized(mHalLock) {
            if (mAidlService != null) {
                try {
                    int[] output = mAidlService.receivePattern();
                    return output;
                
                } catch (RemoteException ignore) {
                    return new int[0];
                }
                
            } else {
                return new int[0];
            }
        }

    }
}