# Guia de Compilação na Nuvem — Suporte Órion Tecnologia (RustDesk Windows)

Este kit contém todos os arquivos visuais processados a partir da logo da **Órion Tecnologia**, o script automatizado de substituição de marca (`customize_orion.py`) e o pipeline de compilação em nuvem (`build-orion-windows.yml`) baseado na arquitetura oficial do [RustDesk no GitHub](https://github.com/rustdesk/rustdesk) e do submódulo [rustdesk/hbb_common](https://github.com/rustdesk/hbb_common/blob/main/src/config.rs).

## 1. O que já foi preparado e configurado neste Kit

| Componente | Configuração Aplicada | Arquivo de Destino no Código-Fonte |
| :--- | :--- | :--- |
| **Nome da Aplicação** | `Suporte Órion Tecnologia` | `libs/hbb_common/src/config.rs` ([config.rs](https://github.com/rustdesk/hbb_common/blob/main/src/config.rs)) e `Cargo.toml` |
| **Ícone do Executável (.ico)** | Multi-resolução (`16x16` a `256x256` px) com fundo transparente | `res/icon.ico` ([build.rs](https://github.com/rustdesk/rustdesk/blob/master/build.rs)) e `flutter/windows/runner/resources/app_icon.ico` |
| **Logo da Interface e Bandeja** | PNGs (`32x32`, `128x128`, `256x256`, `512x512`), SVGs e Base64 embutido | `res/`, `flutter/assets/logo.svg`, `flutter/assets/icon.svg` e constante `ICON` em `config.rs` |
| **Modo de Operação e Rede** | Completo (Bidirecional — Envia e Recebe conexões) usando a rede pública padrão | Mantém os servidores oficiais conforme a [Documentação de Configuração de Clientes](https://rustdesk.com/docs/en/self-host/client-configuration/) |
| **Pipeline GitHub Actions** | Compilação automatizada em `windows-2022` gerando `Suporte Órion Tecnologia.exe` | `.github/workflows/build-orion-windows.yml` (adaptado de [flutter-build.yml](https://github.com/rustdesk/rustdesk/blob/master/.github/workflows/flutter-build.yml) e [Discussão #12862](https://github.com/rustdesk/rustdesk/discussions/12862)) |

## 2. Passo a Passo para Gerar o `.exe` na Nuvem (Sem Instalar Nada no PC)

Como a compilação do RustDesk exige cerca de 15 GB de dependências C++/Rust (`vcpkg`, `LLVM`, `libvpx`, `opus`), todo o processo roda gratuitamente nos servidores do **GitHub Actions**:

1. **Crie o Fork do Repositório Oficial**:
   - Acesse o repositório oficial [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) logado na sua conta do GitHub.
   - Clique no botão **Fork** (canto superior direito) e crie o fork na sua conta (ex.: `seu-usuario/rustdesk`).

2. **Envie os Arquivos do Kit para o seu Fork**:
   - Extraia o arquivo `Kit_Suporte_Orion_Tecnologia_RustDesk.zip` no seu computador.
   - Na página principal do seu fork no GitHub, clique em **Add file** → **Upload files**.
   - Arraste as pastas extraídas do kit (`.github`, `orion_branding`, `res`, `flutter`) para a tela de upload e clique em **Commit changes**.
   - *Alternativa via Git CLI*:
     ```bash
     git clone --recurse-submodules https://github.com/SEU_USUARIO/rustdesk.git
     cd rustdesk
     # Extraia o conteúdo de Kit_Suporte_Orion_Tecnologia_RustDesk.zip na raiz do repositório
     git add .
     git commit -m "Aplicar identidade visual Suporte Orion Tecnologia"
     git push origin master
     ```

3. **Execute a Compilação na Nuvem**:
   - No seu repositório do GitHub, clique na aba **Actions** no topo da página e habilite os workflows caso o GitHub solicite (*"I understand my workflows, go ahead and enable them"*).
   - No menu lateral esquerdo, selecione **Build Suporte Orion Tecnologia (Windows x64)** (ou o workflow nativo **Flutter Nightly Build** se desejar o instalador Flutter completo).
   - Clique no botão **Run workflow** (à direita) → **Run workflow**.

4. **Baixe o seu Executável (`Suporte Órion Tecnologia.exe`)**:
   - A primeira compilação leva cerca de **25 a 35 minutos** (as próximas levam menos tempo graças ao cache automático do `vcpkg`).
   - Ao finalizar com o ícone verde de sucesso, clique na execução concluída, role até a seção **Artifacts** no rodapé da página e baixe o pacote **`Suporte-Orion-Tecnologia-Windows-x64`**.

## 3. Como Lidar com o Aviso do Windows SmartScreen (Sem Certificado Digital)

Como você optou por seguir sem um certificado pago de *Code Signing* (EV/OV), o Windows Defender SmartScreen exibirá o alerta padrão *"O Windows protegeu o computador"* na primeira execução em máquinas novas:

* **Para os seus clientes durante o atendimento**: Oriente o usuário a clicar em **Mais informações** (*More info*) e, em seguida, no botão **Executar assim mesmo** (*Run anyway*).
* **Para máquinas gerenciadas pela Órion Tecnologia**: Desbloqueie o arquivo via PowerShell antes de criar o atalho na área de trabalho executando `Unblock-File -Path ".\Suporte Órion Tecnologia.exe"`.

## 4. Opção Extra de Ícone Compacto Inclusa no Kit

Além do ícone com a logo completa (`res/icon.ico` e `app_icon_orion.ico`), incluímos na pasta `orion_branding/` o arquivo **`app_icon_simbolo_compacto.ico`** contendo apenas o símbolo **"O" com o mouse e sinal wireless**. Caso perceba que em barras de tarefas pequenas (`16x16` pixels) o símbolo isolado fica mais legível do que o texto completo, basta copiá-lo por cima de `res/icon.ico` e `flutter/windows/runner/resources/app_icon.ico`.
