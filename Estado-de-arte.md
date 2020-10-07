
Estado de arte

7 de outubro de 2020
09:11


Estado de arte: vantagens e desvantagens ansible, concorrência

Configuration Management tools - permite ao administrador executar tarefas em várias máquinas ao mesmo tempo e executar múltiplas aplicações com apenas um clique. 


Agentes: tasks.
Nodes: clientes.


Ansible: Plataforma software open-source de automatização escrita em Python que trata do deployment de aplicações, gestão de configurações em multi nós e execuções ad hoc, através da gestão de nós por SSH. 
Com uma curva de aprendizagem mínima, o ansible não depende de software adicional, de outros servidores ou clientes. 

Benefícios Ansible: 
	• Simplicidade. 
	• Curva de aprendizagem alta - A simplicidade da linguagem e da configuração permite ao utilizador ter uma aprendizagem mais simples. Utiliza Python e SSH, apenas.
	• Suporta scripts YAML - formato de serialização de dados.
	• Usa sintaxe Jinja2. 
	• Robusto -  Usa ferramentas para auxiliar a gestão, deployment de aplicações e cloud provisioning (uso de ferramentas para automação de instalações, configurações e gestão de serviços de cloud) sem o uso de software extra. A sua lógica Masterless tem tendência a ser mais seguro, devido aos dados sensíveis poderem estar apenas num lado, ajudando à proteção desses dados através da simplificação da segurança necessária.
	• Deployment - Agentless: Sem a existência de "slaves", o deployment do Ansible é bastante simples e seguro, sendo apenas necessário cada cliente ter o Python 2.5+ instalado.
	• Comunidade - Pertence ao top 5 de projetos com maior contributo no GitHub em 2013.
	• Terminologia - Suporta a execução arbitrária de linhas de comando em múltiplas máquinas, a execução de módulos Ansible e a execução de playbooks. Um módulo Ansible é basicamente um módulo de Python escrito duma maneira amigável para o Ansible. Um playbook é um ficheiro que define uma série de módulos de execução para um determinado grupo de hosts. 
	• "Organização":
		• Um playbook é dividido em grupos de tarefas, em que cada grupo tem atribuído um grupo de hosts. Cada tarefa de cada grupo é executada de forma ordenada. 
		• Possibilita o uso de inventory files, que são ficheiros que contêm um grupo de hosts, agrupados por grupos, com atributos atribuídos a grupos ou utilizadores singulares. 
	• Mais adotado do que o Salt (Mais reviews e forks no Github).
	• Funciona no Windows(gestão difícil).
	• Eficiente.
	• Segue uma ótica de "push".
	• Playbooks são executados sequencialmente, fornecendo ao administrador uma visão mais simples e clara.
	• É descentralizado - é possível uma equipa de Ops executar os seus playbooks, para por exemplo, configurar diversos serviços essenciais, e uma equipa de Devs executar os seus playbooks para instalar/configurar as suas aplicações.
	• Necessita de VPN para atingir clientes remotos.
	• Pode ser convergente caso se use testes, variáveis ou filtros condicionais (when).
	• Hosts através de NAT tornam a tarefa mais complicada.
	• Hosts com o mesmo IP atrás de firewalls diferentes tornam a tarefa quase impossível. 


Desvantagens:

	• Através da ótica de "push", o Ansible torna-se pouco escalável - É diferente "ter que ir " a 100 servidores do que a 1000.
	• Não tem report centralizado - o report é o STDOUT da execução do comando Ansible.
	• Tem módulos diferentes para Windows e para Linux, obrigando o administrador a programar a diferença.
	• Executa, não assegura.



Salt - Ferramenta de gestão de configurações. Instala software, gere clouds e infraestruturas IT através do uso de um repositório central(Master) para  aos seus minions. 

Vantagens:
	• Baseado em Python
	• Documentação tem sido a ser melhorada nos últimos anos.  
	• Minions iniciam um handshake consistindo numa troca de keys criptográficas, obtendo uma ligação TCP encriptada.
	• É possível utilizar SSH.
	• Todas as execuções Salt são guardada por um X número de dias no Master, tornando o debug mais simples.
	• Mais flexível face ao Ansible. 
	• Ligeiramente mais rápido a executar os comandos pois os minions estão em ligação permanente ao Master.


Desvantagens:
	• Mais complicado de implementar do que o Ansible. 
	• Utiliza arquitetura master-minions.
	• Modo pull - agentes ligam-se ao servidor.
	• Menos utilizado do que o Ansible.

Puppet

Puppet is an automated administrative engine for your Linux, Unix, and Windows systems and performs administrative tasks (such as adding users, installing packages, and updating server configurations) based on a centralized specification.

De <https://stackshare.io/stackups/ansible-vs-salt> 

Vantagens:

	• Usa os mesmos módulos tanto para o Windows como para o Linux, pois quem interpreta as diferenças entre as plataformas é o agente do Puppet.
	• Compatível com Linux, Unix, Mac OS e Windows.
	• Executa e assegura.

Desvantagens:
	• Escrito em Ruby e utiliza uma linguagem Ruby-like para criar as suas regras.
	• Os recursos definidos no Puppet master não são aplicados por ordem.
	• Necessita de um software próprio no lado cliente.
	
	





Chef - mais complicado de implementar do que o ansible. Escrito em Ruby?


Chef enables you to manage and scale cloud infrastructure with no downtime or interruptions. Freely move applications and configurations from one cloud to another. Chef is integrated with all major cloud providers including Amazon EC2, VMWare, IBM Smartcloud, Rackspace, OpenStack, Windows Azure, HP Cloud, Google Compute Engine, Joyent Cloud and others.

De <https://stackshare.io/stackups/ansible-vs-salt> 


NetConf - 



Considerações Finais:
Qual software usar? Depende das situações.
Para uma consultoria presencial, o Ansible é o mais indicado, devido à sua simplicidade de implementação. Também acaba por ser mais lucrável para a empresa pois o cliente fica dependente do programador de Ansible para gestão futura.

Para uma consultoria remota, o Puppet torna-se mais ideal , apesar de ter necessidade de se criar um Puppet, por exemplo, na AWS(Amazon Web Services), para que consiga ter ligação com os clientes. É menos lucrável para a empresa pois o Puppet pode tratar de problemas futuros, que com o Ansible teria que ser o programador a tratar.

https://quintagroup.com/cms/python/ansible
https://jensrantil.github.io/post/salt-vs-ansible/
https://stackshare.io/stackups/ansible-vs-salt



