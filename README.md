# Criando_modelagem_dados_grafos_servi-o_streaming
Desafio de curso DIO Neo4J

Código cypher:

CREATE (:Actor)-[:ACTED_IN]->(`Pulp Fiction: Tempo de Violência`:Movie)<-[:WATCHED {rating: 8}]-(:User)-[:WATCHED {rating: 10}]->(`Forrest Gump: O Contador de Histórias`:Movie)<-[:WATCHED {rating: 5}]-(:User)-[:WATCHED {rating: 6}]->(`O Poderoso Chefão (The Godfather)`:Movie)<-[:WATCHED {rating: 7}]-(Daniel:User)-[:WATCHED {rating: 5}]->(`Clube da Luta (Fight Club)`:Movie)<-[:WATCHED {rating: 10}]-(:User),
(Roseli:User)-[:WATCHED {rating: 5}]->(`Guerra nas Estrelas: Uma Nova Esperança (Star Wars: A New Hope)`:Movie)<-[:WATCHED {rating: 8}]-(:User)-[:WATCHED {rating: 7}]->(`Pulp Fiction: Tempo de Violência`)<-[:DIRECTED_IN]-(:Director),
(Daniel)-[:WATCHED {rating: 9}]->(`A Lista de Schindler (Schindler's List)`:Movie)<-[:DIRECTED_IN]-(`Steven Spielberg`:Director),
(Roseli)-[:WATCHED {rating: 8}]->(Matrix:Movie)<-[:WATCHED {rating: 9}]-(Marta:User)-[:WATCHED {rating: 8}]->(`O Resgate do Soldado Ryan (Saving Private Ryan)`:Movie)<-[:DIRECTED_IN]-(`Steven Spielberg`),
(Marta)-[:WATCHED {rating: 8}]->(`Clube da Luta (Fight Club)`)<-[:DIRECTED_IN]-(:Director),
(:Director)-[:DIRECTED_IN]->(`Guerra nas Estrelas: Uma Nova Esperança (Star Wars: A New Hope)`)-[:IN_GENRE]->(:Genre)<-[:IN_GENRE]-(Matrix)-[:IN_GENRE]->(Action:Genre),
(:Director)-[:DIRECTED_IN]->(Matrix)<-[:ACTED_IN]-(:Actor:``),
(:Director)-[:DIRECTED_IN]->(`O Poderoso Chefão (The Godfather)`)-[:IN_GENRE]->(:Genre)<-[:IN_GENRE]-(`Pulp Fiction: Tempo de Violência`),
(:Director)-[:DIRECTED_IN]->(`Forrest Gump: O Contador de Histórias`)-[:IN_GENRE]->(Drama:Genre),
(:Actor:``)-[:ACTED_IN]->(`Clube da Luta (Fight Club)`)-[:IN_GENRE]->(Action),
(:Actor:``)-[:ACTED_IN]->(`O Resgate do Soldado Ryan (Saving Private Ryan)`)-[:IN_GENRE]->(Drama)<-[:IN_GENRE]-(`A Lista de Schindler (Schindler's List)`)<-[:ACTED_IN]-(:Actor),
(:Actor)-[:ACTED_IN]->(`Forrest Gump: O Contador de Histórias`),
(:Actor:``)-[:ACTED_IN]->(`Guerra nas Estrelas: Uma Nova Esperança (Star Wars: A New Hope)`),
(:Actor:``)-[:ACTED_IN]->(`O Poderoso Chefão (The Godfather)`)
