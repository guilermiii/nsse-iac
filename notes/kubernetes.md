A maneira oficial de se criar um cluster kubernetes é através do kubeadm, os provedores de nuvem oferecem um modelo onde o controlplane fica no controle do provedor e o cliente apenas gerencia os workes, tendo toda uma camada de abstração.

Um profissional que começa direto em kubernetes gerenciado terá dificuldades e vai acabar não conseguindo gerenciar um cluster kubeadm.
Na documentação do kubernetes indica para não ter um único controlplane, se ele cair, já era todo o cluster.
![[Pasted image 20261218134152.png]]

Na imagem acima mostra um worker e um controlplane em cada zona de disponibilidade, onde se tem um LoadBalancer no meio do caminho. A documentação da exemplo de uso com HAProxy mas fica a nossa escolha qual loadbalancer será utilizado.

A abordagem do curso opta por um caminho onde o LoadBalancer é do do tipo Network, atuando em camada 4 devido a escolha de abordagem do gerenciamento dos nós de controlplane. Cada controlplane precisa ficar em uma AZ diferente para ter alta disponibilidade, se cair uma Zona com 2 nós é uma perda grande. então não basta ter 2 nós na mesma AZ, precisam ser separados. Ao utilizar um Loadbalancer comum que atua na camada 7 teriamos que gerenciar certificados e configurações especificas no ALB, é mais fácil deixar o NLB trabalhando em camada 4 sem interferir no fluxo dos nós, deixando eles se comunicarem entre sí, de maneira encriptada, NLB vai encaminhar o tráfego apenas.



