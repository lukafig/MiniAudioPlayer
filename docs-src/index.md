# Mini Player de Áudio no HPS da DE10-Standard

- **Aluno:** Luka Figueiredo
- **Curso:** Engenharia da Computação
- **Semestre:** 7
- **Contato:** lukasff@al.insper.edu.br
- **Ano:** 2025

## Começando

Para seguir esse tutorial é necessário:

- **Hardware:** DE10-Standard, cabo serial USB, cabo USB-Blaster, cartão microSD, fone de ouvido P2
- **Softwares:** Quartus 18.01, Buildroot configurado, terminal serial (PuTTY/minicom)
- **Documentos:** [DE10-Standard_User_manual.pdf](https://github.com/Insper/DE10-Standard-v.1.3.0-SystemCD/tree/master/Manual)

!!! warning "Pré-requisitos"
    Este tutorial assume que você já completou os tutoriais anteriores:
    
    - **Tutorial 9 - Buildroot**: Sistema Linux funcional na DE10
    - **Tutorial Extra - Network**: Conexão de rede configurada (para transferência via SCP)

## Motivação

O codec de áudio **WM8731** presente na DE10-Standard é um recurso pouco explorado nos tutoriais da disciplina. Este tutorial mostra como integrar áudio ao sistema Linux embarcado, permitindo criar aplicações multimídia no HPS.

Inspirado no projeto "Áudio na DE10" (2020), este tutorial foi simplificado e atualizado para ser reprodutível e alinhado aos tutoriais oficiais.

----------------------------------------------

## Visão Geral do Sistema

O fluxo de áudio funciona da seguinte forma:

```
┌─────────────┐    ┌──────────┐    ┌─────────────┐    ┌─────────────┐
│  Arquivo    │───►│   ALSA   │───►│   WM8731    │───►│  Fone P2    │
│   .WAV      │    │  Driver  │    │   Codec     │    │  (saída)    │
└─────────────┘    └──────────┘    └─────────────┘    └─────────────┘
     PCM             Kernel          I2S/I2C           Analógico
```

!!! info "Sobre o Codec WM8731"
    O **WM8731** é um codec de áudio da Wolfson/Cirrus Logic com:
    
    - DAC 24-bit para reprodução
    - ADC 24-bit para gravação
    - Taxa de amostragem: 8kHz a 96kHz
    - Interface I2S para dados de áudio
    - Interface I2C para controle/configuração

## Ativando Áudio no Buildroot

### Passo 1: Configurar menuconfig

Abra o menuconfig do Buildroot:

```bash
make menuconfig
```

### Passo 2: Habilitar ALSA-utils

Navegue até:

```
Target packages ->
    Audio and video applications ->
        [*] alsa-utils
            [*] aplay/arecord
            [*] amixer
```

!!! tip "Dica"
    Selecione apenas `aplay/arecord` e `amixer` para manter a imagem menor.

### Passo 3: Compilar

```bash
make
```

!!! warning "Tempo de compilação"
    A primeira compilação pode levar bastante tempo. Compilações subsequentes serão mais rápidas.

Após a compilação, grave a nova imagem no cartão SD conforme o tutorial de Buildroot.

----------------------------------------------

## Testando o Sistema de Áudio

### Verificar dispositivos disponíveis

Conecte-se à DE10 via serial e execute:

```bash
aplay -l
```

**Saída esperada:**

```
**** List of PLAYBACK Hardware Devices ****
card 0: DE10Audio [DE10-Standard Audio], device 0: WM8731 HiFi wm8731-hifi-0 []
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

!!! danger "Se não aparecer nenhum dispositivo"
    Verifique:
    
    1. O kernel possui suporte ALSA habilitado
    2. O device tree está configurado corretamente para o codec
    3. O driver do WM8731 está carregado (`lsmod | grep snd`)

### Ajustar volume

Configure o volume dos canais de saída:

=== "Comandos básicos"

    ```bash
    # Volume do PCM (principal)
    amixer set 'PCM' 90%
    
    # Volume da saída de linha
    amixer set 'Line Out' 100%
    ```

=== "Ver todos os controles"

    ```bash
    amixer contents
    ```

=== "Interface interativa"

    ```bash
    alsamixer
    ```

----------------------------------------------

## Transferindo Arquivos de Áudio

### Formato suportado

!!! note "Formato WAV recomendado"
    - **Formato:** WAV (RIFF)
    - **Codificação:** PCM (não comprimido)
    - **Bits:** 16-bit
    - **Taxa de amostragem:** 44100 Hz ou 48000 Hz
    - **Canais:** Stereo ou Mono

### Converter áudio (no PC host)

Se seu arquivo não estiver no formato correto, use `ffmpeg`:

```bash
ffmpeg -i entrada.mp3 -acodec pcm_s16le -ar 44100 -ac 2 saida.wav
```

### Enviar via SCP

```bash
scp musica.wav root@<IP_DA_DE10>:/root/
```

!!! example "Exemplo"
    ```bash
    scp musica.wav root@192.168.0.150:/root/
    ```

----------------------------------------------

## Reproduzindo Áudio

### Comando básico

```bash
aplay musica.wav
```

### Opções úteis do aplay

| Opção | Descrição |
|-------|-----------|
| `-D hw:0,0` | Especifica o dispositivo |
| `-v` | Modo verbose |
| `-q` | Modo silencioso |
| `--dump-hw-params` | Mostra parâmetros do hardware |

**Exemplo com opções:**

```bash
aplay -v -D hw:0,0 musica.wav
```

----------------------------------------------

## Mini Player Script

Crie um script interativo para facilitar a reprodução:

### Criar o script

```bash
nano /root/player.sh
```

### Código do player

```bash
#!/bin/sh
# Mini Player DE10-Standard
# Uso: ./player.sh

clear
echo "╔═══════════════════════════════╗"
echo "║   Mini Player DE10-Standard   ║"
echo "╚═══════════════════════════════╝"
echo ""
echo "Comandos:"
echo "  1) Listar arquivos WAV"
echo "  2) Reproduzir arquivo"
echo "  3) Ajustar volume"
echo "  4) Parar reprodução"
echo "  5) Sair"
echo ""

while true; do
    echo -n "[player]> "
    read op
    case $op in
        1) 
            echo "--- Arquivos disponíveis ---"
            ls -lh *.wav 2>/dev/null || echo "Nenhum arquivo .wav encontrado"
            echo ""
            ;;
        2) 
            echo "Digite o nome do arquivo:"
            read f
            if [ -f "$f" ]; then
                echo "Reproduzindo: $f"
                aplay "$f"
            else
                echo "Erro: arquivo não encontrado"
            fi
            ;;
        3) 
            echo "Volume atual:"
            amixer get 'PCM' | grep -o '[0-9]*%'
            echo "Novo volume (0-100):"
            read v
            amixer set 'PCM' "$v%" > /dev/null
            echo "Volume ajustado para $v%"
            ;;
        4)
            killall aplay 2>/dev/null
            echo "Reprodução parada"
            ;;
        5) 
            echo "Até logo!"
            exit 0 
            ;;
        *) 
            echo "Opção inválida" 
            ;;
    esac
done
```

### Tornar executável

```bash
chmod +x /root/player.sh
```

### Executar

```bash
./player.sh
```

----------------------------------------------

## Entendendo o ALSA

!!! info "O que é ALSA?"
    **ALSA** (Advanced Linux Sound Architecture) é o subsistema de áudio padrão do kernel Linux desde a versão 2.6.

### Arquitetura do ALSA

```
┌────────────────────────────────────────────────────┐
│                   Espaço do Usuário                │
├────────────────────────────────────────────────────┤
│  aplay  │  amixer  │  alsamixer  │  Aplicações    │
├────────────────────────────────────────────────────┤
│                    libasound (alsa-lib)            │
├────────────────────────────────────────────────────┤
│                   Espaço do Kernel                 │
├────────────────────────────────────────────────────┤
│  ALSA Core  │  PCM  │  Control  │  Timer  │  Seq  │
├────────────────────────────────────────────────────┤
│                 Driver do Hardware                 │
│                    (snd-soc-wm8731)                │
├────────────────────────────────────────────────────┤
│                      Hardware                      │
│                  Codec WM8731                      │
└────────────────────────────────────────────────────┘
```

### Arquivos de dispositivo

O ALSA cria dispositivos em `/dev/snd/`:

| Dispositivo | Descrição |
|-------------|-----------|
| `controlC0` | Interface de controle (mixer) |
| `pcmC0D0p` | Dispositivo de playback |
| `pcmC0D0c` | Dispositivo de captura |
| `timer` | Timer do ALSA |

----------------------------------------------

## Troubleshooting

### :x: Erro: "aplay: command not found"

!!! danger "Causa"
    O pacote `alsa-utils` não foi habilitado no Buildroot.

**Solução:**

1. Execute `make menuconfig` no Buildroot
2. Habilite `Target packages → Audio and video applications → alsa-utils`
3. Recompile com `make`
4. Grave a nova imagem no SD

----------------------------------------------

### :x: Erro: "aplay: device_list:268: no soundcards found"

!!! danger "Causa"
    O kernel não possui suporte ao codec ou o device tree está incorreto.

**Verificações:**

```bash
# Verificar módulos de áudio carregados
lsmod | grep snd

# Verificar device tree
cat /proc/device-tree/sound/status
```

**Solução:**

1. Verifique se o kernel foi compilado com suporte ALSA
2. Confirme que o device tree inclui o nó do codec WM8731

----------------------------------------------

### :x: Áudio distorcido ou com ruído

!!! danger "Causa"
    Formato do arquivo incompatível ou taxa de amostragem incorreta.

**Solução:**

Converta o arquivo para o formato correto:

```bash
ffmpeg -i arquivo.mp3 -acodec pcm_s16le -ar 48000 -ac 2 arquivo.wav
```

----------------------------------------------

### :x: Volume muito baixo

**Solução:**

Ajuste todos os controles de volume:

```bash
amixer set 'PCM' 100%
amixer set 'Line Out' 100%
amixer set 'Output Mixer HiFi' on
```

----------------------------------------------

## Referências

- :link: [ALSA Project - Documentação Oficial](https://www.alsa-project.org/wiki/Main_Page)
- :link: [WM8731 Datasheet](https://www.cirrus.com/products/wm8731/)
- :link: [Linux Sound Subsystem Documentation](https://www.kernel.org/doc/html/latest/sound/index.html)
- :link: [DE10-Standard User Manual](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1081&PartNo=4)
- :link: [Tutorial 2020 - Áudio na DE10](https://insper.github.io/Embarcados-Avancados/Tutorials/2020-Audio/)
- :link: [Buildroot Manual](https://buildroot.org/downloads/manual/manual.html)
