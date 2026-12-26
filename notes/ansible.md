Playbook -> objetivo master que será quebrado em varios plays que subsequentemente várias tasks(tarefas) menores
Role -> estrutura padronizada de diretórios e arquivos reutilizáveis. 
tarefa -> ação que terá como alvo um host definido no play, a task é a menor unidade de ação.
um host fica dentro de um arquivo que é chamado de inventário no contexto do ansible. nesse arquivo nada mais tem do que o endereço dos hosts, o nome do arquivo não precisa se chamar inventário.

handler -> toda vez que precisamos ter dependencia entre tasks, onde uma depende da outra, esse componente vai ser usado. 
handler vai ser a tarefa filho. ele é notificado a partir de um parametro configurado na task pai

![[Pasted image 20261218143240.png]]

Para rodar o ansible a partir da minha máquina preciso além do ansible instalado, o plugin do aws ssm connection precisa estar instalado também. tudo depende de qual pacote do ansible eu instalei. lista os plugins : `ansible-galaxy collection list`

## Inventário Estático VS Inventário Dinámico.

Estático -> IP direto no arquivo - toda vez que tiver modificacao no instance ID e no ip das máquinas precisa ficar alterando o arquivo.

Dinamico -> faz filtro através de uma tag específica e recupera o instance id e ou ip dinamicamente, o ansible precisa se conectar a aws.

exemplo estático de um inventário

![[Pasted image 20261218151412.png]]

![[Pasted image 20261218151721.png]]

Playbook de exemplo ^^