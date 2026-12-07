<p align="center">
  <img src="assets/icon.png" width="128" alt="BytSend">
</p>
<h1 align="center">BytSend</h1>
<p align="center"><b>Leitor de e-mail gratuito para Windows, macOS e Linux</b><br>Sem anúncios · sem assinatura · seus e-mails ficam no seu computador</p>
<p align="center"><a href="https://bytsend.com/cliente-de-email"><b>⬇ Baixar na página oficial</b></a> · <a href="https://github.com/paulowerner/bytsend-desktop/releases/latest">Versão mais recente</a></p>
<p align="center"><img src="assets/tela.webp" width="820" alt="Caixa de entrada do BytSend"></p>

> ✅ **Grátis de verdade.** Os instaladores ficam neste repositório público. Use à vontade, em casa ou na sua empresa — sem anúncios, sem assinatura e sem limite de contas.

## Recursos

### Contas e conexão
- **Todas as contas num só lugar**: Gmail e Google Workspace (senha de app), iCloud, Yahoo, UOL, Zoho, domínio próprio (Hostinger, Locaweb, cPanel…) e qualquer IMAP/SMTP.
- **Configuração automática, como o Thunderbird**: lê a autoconfiguração do seu domínio, os registros SRV e MX e testa as portas sozinho (993/143 · 465/587). Se precisar, tem o modo manual.
- Configurações › Contas mostra servidor, porta e segurança de entrada e envio, com **Testar e salvar** e **Remover conta**.
- Cada conta com **ícone e cor** na barra lateral.

### Caixa de entrada
- A caixa **aparece na hora** ao abrir (cópia local criptografada) e é atualizada em seguida.
- **Entrada e Spam verificados a cada 20 s**; todas as pastas a cada 3 min; botão **Verificar agora**.
- **Avisos** de e-mail novo (no app e do sistema), inclusive **“Novo em Financeiro”** quando uma regra manda direto para uma pasta.
- **Contador de não lidos** em todas as pastas; o mais novo sempre em primeiro.
- **Pesquisa** em todas as contas (sem diferença de acentos), com **X** para limpar.
- **Favoritos ⭐** (sincronizado com a estrela do Gmail).

### Anti-spam e regras
- **Marcar como spam** um e-mail, **o remetente** ou **o domínio inteiro (lista negra)** — vale para os antigos e para os novos.
- **Não é spam**: traz de volta todos os e-mails daquele remetente, **avisa o servidor** (marca `$NotJunk`, como Thunderbird/Outlook) e, daí em diante, o que o filtro do servidor jogar no Spam volta sozinho. Também dá para **confiar no domínio inteiro**.
- **Regras de pastas**: “tudo deste remetente/domínio vai para Financeiro” — para os antigos e os novos.
- Tudo acontece **no servidor**: mover, lido, estrela, lixeira e spam valem no celular e no webmail também.

### Escrever e enviar
- Respostas sugeridas de acordo com o conteúdo do e-mail.
- **Anexos** (botão ou arrastar e soltar), com aviso de tamanho e de arquivos bloqueados pelos servidores.
- **Verificação ortográfica** em vários idiomas ao mesmo tempo, com aviso antes de enviar.
- **Estúdio de assinaturas**: 14 modelos profissionais, ícones, redes sociais, botão de ação, banner, foto ou logo. As imagens vão embutidas e aparecem no Gmail e no Outlook.

### Ler, imprimir e guardar
- Imagens externas **bloqueadas por padrão** (contra rastreamento), com “mostrar” e “sempre mostrar deste remetente”.
- Alerta de **remetente falso** (SPF/DKIM/DMARC) e de anexos perigosos.
- **Imprimir** e **Salvar em PDF** só a mensagem (sem impressora instalada, abre o PDF para imprimir ou salvar); **salvar o .eml** original.
- **Lixeira** guarda por 30 dias.

### Senha para abrir o app
- Ligue a senha e o BytSend pede um **PIN de 4 dígitos toda vez que abre** — sem jeito de pular.
- **Bloqueio automático** quando você se afasta e **espera crescente** depois de senhas erradas.
- Contas, senhas e mensagens ficam **criptografadas no computador**: quem sentar na sua máquina não vê nada.

### Senha nas pastas (separada do PIN)
- **Cada pasta pode ter a própria senha**, diferente do PIN do app — por exemplo Favoritos, Financeiro ou Clientes.
- Mesmo com o app aberto, a pasta só abre com a senha dela; **some da busca** enquanto está trancada.
- **Tranca de novo** quando o app bloqueia ou fecha.

### Privacidade
- Senhas das contas no **cofre do sistema** (nunca em texto); login oficial Google/Microsoft preparado (OAuth + PKCE).
- Sem anúncios, sem rastreamento, sem coleta de dados de uso.

### Backup
- Arquivo **.bytsend criptografado (AES-256)** com contas e senhas, regras, lista negra, pastas, agenda, tarefas, assinatura e configurações.
- **Salvar no computador** ou **enviar para o seu e-mail**; **restaurar** no computador novo sem digitar as senhas de novo.

### Organização
- **Agenda** do mês com várias agendas.
- **Tarefas** em lista, post-its ou quadro.
- **3 temas** (Cinza, Azul, Grafite) + cor de destaque, densidade e tamanho do texto; **15 idiomas**.

### Sempre atualizado
- Avisa quando sai versão nova e **atualiza com um clique** (no Linux .deb e .rpm, o sistema pede a sua senha).

## Windows

| Sistema | Arquivo |
|---|---|
| Windows 10 / 11 (64 bits — maioria dos PCs) | [BytSend-Setup-x64.exe](https://github.com/paulowerner/bytsend-desktop/releases/latest/download/BytSend-Setup-x64.exe) |
| Windows 10 / 11 (ARM64) | [BytSend-Setup-arm64.exe](https://github.com/paulowerner/bytsend-desktop/releases/latest/download/BytSend-Setup-arm64.exe) |

Baixe o instalador e execute. O BytSend se atualiza sozinho quando sair uma versão nova.

## Linux

| Sistema | Arquivo |
|---|---|
| Ubuntu, Mint, Debian | `BytSend-amd64.deb` |
| Fedora, Rocky, AlmaLinux, openSUSE | `BytSend-x86_64.rpm` |
| Qualquer distribuição | `BytSend-x86_64.AppImage` |
| Arquivo compactado | `BytSend-x64.tar.gz` |

**Ubuntu, Linux Mint, Debian**
```sh
wget -O /tmp/bytsend.deb https://github.com/paulowerner/bytsend-desktop/releases/latest/download/BytSend-amd64.deb
sudo apt install /tmp/bytsend.deb
```

**Fedora, Rocky, AlmaLinux**
```sh
sudo dnf install https://github.com/paulowerner/bytsend-desktop/releases/latest/download/BytSend-x86_64.rpm
```

**openSUSE**
```sh
wget -O /tmp/bytsend.rpm https://github.com/paulowerner/bytsend-desktop/releases/latest/download/BytSend-x86_64.rpm
sudo zypper install --allow-unsigned-rpm /tmp/bytsend.rpm
```

macOS: em breve.

---

Este repositório guarda apenas os instaladores. O BytSend é gratuito, sem anúncios e sem assinatura. O aplicativo verifica e instala atualizações a partir das versões publicadas aqui.
