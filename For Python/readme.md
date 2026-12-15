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


## 4. Desinstalar a unidade

Se você instalou a unidade manualmente no caminho da seção 2 e não quer mais usá-la, pare e desabilite o serviço antes de remover o arquivo:

```bash
sudo systemctl disable --now meu-script.service
sudo rm -- /etc/systemd/system/meu-script.service
sudo systemctl daemon-reload
systemctl list-unit-files meu-script.service
```

Se a listagem ainda mostrar a unidade, confira se existe outra cópia antes de excluir mais arquivos. Esses passos não apagam o script, o ambiente virtual nem o log existente.

Referência: [systemd-analyze verify](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html) e [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html).
