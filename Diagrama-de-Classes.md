Diagrama de Classes
![](https://github.com/gabriel-py/debeauty/blob/main/Diagrama%20de%20classes%20(1).png)

Descrição das Classes:

Usuário: Classe mãe das classes cliente e colaborador; contém os dados comuns a todos os usuários, seja ele cliente ou colaborador

Cliente: Representa o usuário cliente, com suas especificidades

Colaborador: Representa o usuário colaborador, com suas especificidades

Pedido: Representa o pedido, uma entidade feita por um cliente e composta por solicitações; possui um status (finalizado, a procura de colaborador ou cancelado) e uma faixa de horário definida pelo cliente na qual todas as solicitações devem ser encaixadas, sem sobreposição, obviamente. (dois serviços para um mesmo cliente não podem ser agendados para um mesmo horário; cabe ao sistema organizar e montar a logística de forma a otimizar o tempo do cliente)

Solicitação: Entidade que representa a solicitação de serviço, especificando o ramo do serviço, o cliente, o colaborador e as especificações do cliente (textos, fotos, etc). Uma ou mais solicitações compõem um pedido

Post: Representa um post, contendo seu autor (usuário colaborador) e suas mídias (texto e imagem).

Ramo: Representa um ramo de serviços dentro da área de moda, beleza ou estética (roupas e vestuário, cabelos femininos, maquiagem, unhas, etc)