

###1.  Tornar Script Executavel###  
    chmod +x /caminho/do/script/script.py


###2. Ativar  ambiente virtual###
    source venv/bin/activate


###3. Instalar dependencias###
    pip install -r requirements.txt

###4. Testar script###
    python script.py


    ###5. colocar o arquivo de serviço no systemd###
    sudo cp script.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable script.service
    sudo systemctl start script.service
    sudo systemctl status script.service
    sudo systemctl stop script.service
    sudo systemctl restart script.service





