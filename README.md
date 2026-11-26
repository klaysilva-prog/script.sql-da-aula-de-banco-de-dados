#Exercícios plataforma hospedagens - 19/11/2026

/*Para resolução dos exercícios, utilize a função "Reverse Engineer"
disponível em "Database" localizado na parte superior do MySQL,
para gerar os Diagramas Lógicos e facilitar a resolução dos problemas.*/

/*
1. Exiba somente os campos com o valor mais alto
de aluguel.
*/

SELECT *
FROM imoveis
WHERE aluguel = (
    SELECT MAX(aluguel)
    FROM imoveis
);

/*
2. Realize uma consulta que mostre o nome do cliente que mais
gastou, além de exibir o total de dias passados na hospedagem
*/
SELECT 
    c.nome,
    SUM(DATEDIFF(h.data_saida, h.data_entrada)) AS total_dias,
    SUM(h.valor_total) AS total_gasto
FROM clientes c
INNER JOIN hospedagens h
    ON c.id_cliente = h.id_cliente
GROUP BY c.id_cliente, c.nome
ORDER BY total_gasto DESC
LIMIT 1;

/*
3. Desenvolva uma consulta em que sejam exibidos os tipos 
de imóveis mais bem avaliados, junto com os comentários.
*/

SELECT 
    i.tipo,
    a.nota,
    a.comentario
FROM imoveis i
INNER JOIN avaliacoes a
    ON i.id_imovel = a.id_imovel
ORDER BY a.nota DESC;
/*
4.Agora, realize uma consulta que retorne, além das 
avaliações e comentários, o nome do proprietario
e cidade da hospedagem dos tipos hoteis.
*/

SELECT
    a.nota,
    a.comentario,
    p.nome AS proprietario,
    i.cidade
FROM imoveis i
INNER JOIN avaliacoes a
    ON i.id_imovel = a.id_imovel
INNER JOIN proprietarios p
    ON i.id_proprietario = p.id_proprietario
WHERE i.tipo = 'Hotel';
