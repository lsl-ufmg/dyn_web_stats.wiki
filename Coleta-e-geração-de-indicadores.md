# Executar coleta

## Logar na máquina que estamos utilizando
```Bash
ssh root@150.164.203.80
su - ceweb
tmux a
```

## Iniciar coleta
```Bash
cd ~/dyn_web_stats
ruby bin/dyn_web_stats crawl -n mapaweb_nova
```

## Quando a coleta finalizar, gerar os indicadores atualizados

### Indicadores de escalonamento

```Bash
ruby script.rb
```

Este script irá gerar entradas nos arquivos out.csv e temporal.csv. Como otimização ele salva em uma base local o que já foi calculado, então somente os dados mais novos serão escritos no arquivo. Se for necessário gerar os dados do zero basta remover todos os dumps da pasta com ``rm *.dump`` e executar o script de novo.

### Indicadores W3C

Executar o server do vnu que será utilizado para validação. Este código irá bloquear o terminal, então é necessário executá-lo em outra janela do tmux:

```Bash
java -cp vnu.jar nu.validator.servlet.Main 8888 2&> /dev/null
```

Após isso, basta executar o vnu.rb para gerar o arquivo w3c.csv:

```Bash
ruby vnu.rb
```

Este arquivo contém o número de erros e warnings por página coletada. Como são milhões de página, é inviável exibir todas elas no dashboard. Por isso o script group.rb pega o w3c.csv e agrupa os erros e warnings por domínio, reduzindo o tamanho para apenas 57 entradas.

```Bash
ruby group.rb w3c.csv
```

Finalmente podemos executar o script que irá calcular tamanho médio e total de páginas por domínio:

```Bash
ruby group_size.rb temporal.csv
```

Após todas estas execuções teremos os dois arquivos utilizados no dashboard: ``out.csv``, ``group_size.csv`` e ``group.csv``.