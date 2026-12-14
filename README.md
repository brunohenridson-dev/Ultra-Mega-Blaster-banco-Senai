para executar va até o program.cs e de um dotnet run naquele arquivo vai abrir o seu endereço localHost e depois voce coloca a barra e escreve swagger exemplo se o seu
endereço der "http://localhost:5287/", voce poe "http://localhost:5287/swagger" para ver as requisições e a interface do programa.

O programa é estruturado com o models.cs, tendo as classes e suas definições,além de listas de objetos com as definições das classes. no começo do models.cs 
foi usado private set pra dar mais segurança, mas acabou criando bugs que eu não sabia resolver,então virou init ao invéz do private set, que define na hora,
sem deixa mudar depois. o models.cs tambem tem alguns métodos básicos do programa,junto com algumas exceções. a pasta exceptions tem o resto das exceções, o bancodbcontext.cs
tem as restrições do banco de dados além de estar prenchido com contas,clientes e dados para testar,essa é a pasta que se comunica com o banco de dados.
os controllers tem os métodos post,patch,delete e get as restrições do método e o seu endereço de rota e por fim a pasta Dtos tem o Dtos do programa.

ATENÇÃO
os merges dos pulls requests acabaram ficando um pouco bugado,como eu fiz pelo site acabei upando via zip pra não upar arquivo por arquivo,mas o win11 ele muda o nome
do arquivo e adiciona +1,então eu acabei não substituindo os arquivos mas adicionando eles e tive que deletar o bloat. os ultimos pulls requests foram certos



