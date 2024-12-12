## Diagrama UML de Entidades

A fim de auxiliar o entendimento das entidades, foi criado o seguinte diagrama:

![Hello Family](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/Pontes-de-Geracoes/back-end/refs/heads/develop/UML/diagrama_entidades.puml)

## Digrama de relacionamento de entidades (ERD)

![image](https://github.com/user-attachments/assets/9b9be22e-5b86-4724-a8ae-eb5bb8a7032a)

### Relacionamento entre as entidades (cardinalidade)
Considerando as seguintes restrições:
* Um usuário pode participar de 0 ou muitos (N) encontros
* Um encontro tem necessariamente mais de um usuário
* Um usuário tem 1 a N necessidades
* Uma necessidade pode pertencer de 0 a N usuários

#### Cardinalidade
* User <-> Meeting : N:N 
* User <-> Necessities : 1:N