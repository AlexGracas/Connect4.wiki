Esta é uma explicação do funcionamento da tela de Lobby.

O modelo da tela de Lobby presente inicialmente no projeto apresenta o nome dos dois jogadores. 
A tela de Lobby, como todo o projeto funciona no padrão MVC. Os arquivos envolvidos:
**Model**: [Jogo](https://github.com/AlexGracas/Connect4/blob/master/Connect4/Models/Jogo.cs)
**Control**: [JogoController](https://github.com/AlexGracas/Connect4/blob/master/Connect4/Controllers/JogoController.cs)
**View**: [Lobby.cshtml](https://github.com/AlexGracas/Connect4/blob/master/Connect4/Views/Jogo/Lobby.cshtml)

## Recuperação do Nome

Ao digitarmos a URL http://localhost:60354/Jogo/Lobby/"_ID_" onde ID será a propriedade ID de um objeto Jogo, o servidor de aplicação irá transformar esta requisição em uma chamada para a Controller Jogo, representada pela classe JogoController. E irá executar a ação HTTPGet Lobby.

A controller recupera o objeto jogo do banco e retorna a view com o model do jogo.

### ## Include
Quando carregamos um objeto do banco de dados, por padrão o EF irá trazer somente as propriedades com [tipos primitivos](https://docs.microsoft.com/pt-br/dotnet/framework/data/adonet/entity-data-model-primitive-data-types).
Caso uma propriedade não seja do tipo primitivo é necessário carregar esta propriedade explicitamente.

No trecho de código, presente na ação Lobby, as linhas Include(j => j.Jogador1) e Include(j => j.Jogador2) requisita explicitamente que as propriedades sejam carregadas.

var jogo = _context.Jogos
                .Include(j => j.Jogador1)
                .Include(j => j.Jogador2)
                .Where(j => j.Id == id)
                .Select(j => j)
                .FirstOrDefault();


 