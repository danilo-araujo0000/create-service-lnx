# Executar um script Python como serviço no Linux

Este guia usa o modelo [`service.service`](service.service) em uma distribuição com systemd. Tenha um script Python e uma conta local sem privilégios de administrador para executá-lo.

## 1. Preparar e testar o script

No diretório do seu projeto, como o usuário que vai executar o serviço:

```bash
python3 -m venv venv
# Execute a próxima linha apenas se o seu projeto tiver requirements.txt.
./venv/bin/python -m pip install -r requirements.txt
./venv/bin/python script.py
```

Se o script ficar rodando, encerre o teste com Ctrl+C antes de iniciar o serviço. O modelo chama o interpretador do ambiente virtual diretamente, então não precisa ativar o venv nem executar `chmod +x` no script.

## 2. Ajustar e instalar a unidade

Faça uma cópia de `service.service` com o nome `meu-script.service` e ajuste:

- `ExecStart`: caminhos absolutos para o Python do venv e para o script.
- `WorkingDirectory`: caminho absoluto do diretório do projeto.
- `User`: a conta local usada no teste, com acesso ao projeto.
- `Environment="PATH=..."`: aponte para o diretório `bin` do venv, como no modelo. Se o script chamar outros programas, inclua os diretórios necessários no valor de `PATH` ou use caminhos absolutos.

Na pasta onde salvou a cópia, valide a unidade antes de instalá-la:

```bash
sudo systemd-analyze verify ./meu-script.service
sudo install -m 0644 ./meu-script.service /etc/systemd/system/meu-script.service
sudo systemctl daemon-reload
sudo systemctl enable --now meu-script.service
sudo systemctl status meu-script.service
```

## 3. Consultar os logs ou parar o serviço

Com o modelo sem alterações nas diretivas `StandardOutput` e `StandardError`, a saída do script vai para o arquivo abaixo. Se você mudou o caminho no modelo, use o novo caminho no `tail`.

```bash
sudo tail -f /var/log/nome_do_servico.log
sudo journalctl -u meu-script.service -n 50 --no-pager
```

O journal ajuda a identificar falhas na inicialização da unidade. Para parar o serviço e impedir a inicialização automática, use `sudo systemctl disable --now meu-script.service`.

### Se o log demorar a aparecer

Como o serviço redireciona stdout e stderr para um arquivo, a saída do Python pode ficar temporariamente em buffer. Se `systemctl status meu-script.service` indicar que o processo está ativo, mas as mensagens de `print()` aparecerem em lotes, acrescente `-u` ao interpretador na sua cópia da unidade:

```ini
ExecStart=/caminho/para/seu/venv/bin/python -u /caminho/para/seu/script.py
```

Aplique a alteração conforme a seção 5 e acompanhe o arquivo com `sudo tail -f /var/log/nome_do_servico.log`. Isso reduz o atraso da saída do Python, mas não cria mensagens que o script não emite nem corrige um processo travado. Para uma mensagem isolada, o próprio script pode usar `print("...", flush=True)`.

Referência: [opção -u do Python](https://docs.python.org/3/using/cmdline.html#cmdoption-u).

### Se o script reiniciar repetidamente

O modelo usa `Restart=always` e `RestartSec=5`: se o script terminar sozinho, mesmo com código de saída 0, o systemd tenta executá-lo novamente após 5 segundos. Isso é útil para processos contínuos, mas não para scripts que devem rodar uma única vez. Para uma tarefa de execução única, não use essa política de reinício.

Para investigar sem deixar o script em loop, rode `sudo systemctl stop meu-script.service`. Essa parada manual não aciona o reinício automático e não muda a configuração de inicialização no boot. Consulte os logs acima, corrija a causa e só então inicie de novo com `sudo systemctl start meu-script.service`. Veja [`Restart=` no manual do systemd](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html#Restart=).

### Se o serviço falhar antes de executar o Python

Consulte primeiro a configuração efetiva e o motivo da falha:

```bash
sudo systemctl cat meu-script.service
sudo systemctl status meu-script.service --no-pager
sudo journalctl -u meu-script.service -b -n 50 --no-pager
```

Alguns códigos do systemd indicam que a inicialização falhou antes de o script começar:

| Status | O que conferir no modelo |
| --- | --- |
| `200/CHDIR` | O diretório de `WorkingDirectory` existe e o usuário consegue acessá-lo. |
| `203/EXEC` | O interpretador em `ExecStart` existe, o venv não foi movido e o binário pode ser executado. |
| `209/STDOUT` | O diretório do arquivo configurado em `StandardOutput` existe e a saída pode ser aberta. |
| `217/USER` | A conta indicada em `User` existe e é válida no sistema. |

Substitua os caminhos e o usuário pelos valores reais da unidade. Por exemplo, verifique o interpretador com `sudo -u seu_usuario /caminho/para/seu/venv/bin/python --version`. Não execute o serviço como root apenas para contornar permissões. Se o Python inicia, mas retorna um traceback (como `ModuleNotFoundError`), investigue o ambiente virtual e o log do script em vez de tratar o erro como uma falha de execução do systemd. Depois de corrigir a unidade, aplique as alterações conforme a seção 5.

Referência: [códigos de saída do systemd](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#Process%20Exit%20Codes).

## 4. Desinstalar a unidade

Se você instalou a unidade manualmente no caminho da seção 2 e não quer mais usá-la, pare e desabilite o serviço antes de remover o arquivo:

```bash
sudo systemctl disable --now meu-script.service
sudo rm -- /etc/systemd/system/meu-script.service
sudo systemctl daemon-reload
systemctl list-unit-files meu-script.service
```

Se a listagem ainda mostrar a unidade, confira se existe outra cópia antes de excluir mais arquivos. Esses passos não apagam o script, o ambiente virtual nem o log existente.

## 5. Aplicar mudanças depois da instalação

- **Mudou só o script Python?** Depois de testar com o Python do venv, reinicie o serviço com `sudo systemctl restart meu-script.service`. Não é preciso rodar `daemon-reload` se o arquivo `.service` não mudou.
- **Mudou o arquivo `.service`?** Valide e reinstale a cópia ajustada como na seção 2. Em seguida, execute `sudo systemctl daemon-reload` e `sudo systemctl restart meu-script.service`. O primeiro faz o systemd reler a configuração da unidade; o segundo inicia o processo com a configuração nova.

O reinício interrompe a execução atual. Depois, confira `systemctl status meu-script.service` e, se houver erro, consulte os logs da seção 3. Veja a diferença entre recarregar a unidade e reiniciar o processo no [manual do systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html).

## 6. Serviços que dependem de rede no boot

O modelo usa `After=network.target`. Isso ordena a inicialização, mas não garante que o endereço IP já esteja configurado nem que uma API remota esteja acessível.

Se o script for um cliente que realmente precisa da rede antes de iniciar, substitua a diretiva de rede na seção `[Unit]` da sua cópia por:

```ini
Wants=network-online.target
After=network-online.target
```

Confira se o serviço de espera correspondente ao gerenciador de rede da distribuição está habilitado (por exemplo, NetworkManager ou systemd-networkd). Não habilite ambos indiscriminadamente.

```bash
systemctl is-enabled NetworkManager-wait-online.service
systemctl is-enabled systemd-networkd-wait-online.service
```

Essa espera pode atrasar o boot e não garante acesso à internet ou à API específica. Mesmo depois de iniciar, o script deve lidar com indisponibilidade temporária, usando timeout e novas tentativas com intervalo. Se o script não depende de conectividade inicial, mantenha o modelo original. Para aplicar a mudança à unidade instalada, siga a seção 5.

Referência: [documentação do systemd sobre inicialização e rede](https://systemd.io/NETWORK_ONLINE/).

Referência: [systemd-analyze verify](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html) e [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html).
