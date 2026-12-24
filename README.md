# Diarinha — Calculadora de Diárias

Aplicação web para estimar o custo e o saldo de uma viagem a serviço, considerando diárias, hotel, alimentação, deslocamentos, auxílio-alimentação e adicional de hospedagem no Rio de Janeiro.

A solução roda diretamente no navegador e não exige instalação de dependências, servidor ou banco de dados.

## Recursos

- Seleção do grupo do cargo e do tipo de destino
- Cálculo automático da quantidade de diárias e dias úteis
- Entrada de período por calendário ou formato brasileiro (`dd/mm/aaaa`)
- Ajuste manual das noites/dias de hospedagem
- Estimativa de hotel, alimentação e deslocamento local
- Adicional escalonado para hospedagem no Rio de Janeiro
- Cálculo do valor máximo sugerido por noite de hotel
- Indicador de saldo positivo ou negativo
- Resumo completo copiável para a área de transferência
- Interface responsiva para computador e dispositivos móveis

## Como usar

1. Abra o site publicado pelo GitHub Pages ou o arquivo `index.html` no navegador.
2. Selecione o grupo do cargo.
3. Selecione o tipo de destino.
4. Informar datas de início e retorno da viagem.
5. Informe o período de hospedagem; a quantidade pode ser ajustada manualmente ou retornada ao cálculo automático.
6. Se a viagem for para Brasília, Manaus, Rio de Janeiro ou São Paulo, indique se haverá hospedagem no Rio de Janeiro.
7. Informe os valores de hotel, deslocamento local, alimentação e auxílio-alimentação.
8. Consulte o resultado automático e copie o resumo, se necessário.

## Estrutura do projeto

```text
.
├── index.html   # Interface, estilos e lógica da aplicação
├── 117898.png   # Mascote da interface, quando disponível
└── README.md
```

O projeto foi desenvolvido como uma página estática. Todo o cálculo é executado no navegador com HTML, CSS e JavaScript.

## Regras consideradas

### Grupos e destinos

A diária unitária depende do grupo selecionado e da categoria do destino:

| Grupo | Destino 1 | Destino 2 | Destino 3 |
|---|---:|---:|---:|
| A — Ministro | R$ 900,00 | R$ 800,00 | R$ 750,00 |
| B — CNE/CCE-18 | R$ 800,00 | R$ 700,00 | R$ 650,00 |
| C — CCE-17 a CCE-13 | R$ 600,00 | R$ 515,00 | R$ 455,00 |
| D — Demais cargos | R$ 425,00 | R$ 380,00 | R$ 335,00 |

Os tipos de destino são:

1. Brasília, Manaus, Rio de Janeiro ou São Paulo
2. Outra capital
3. Demais deslocamentos

### Quantidade de diárias

- Viagem de um único dia: `0,5 diária`
- Com noites de hotel: quantidade de noites + `0,5 diária` quando o período possui mais dias do que noites
- Sem noites de hotel: `0,5 diária`

### Adicional de deslocamento

O cálculo aplica um adicional único de **R$ 95,00**.

### Auxílio-alimentação

O desconto estimado considera:

```text
(auxílio mensal Ì 22) × quantidade de dias úteis do período
```

O valor mensal padrão é **R$ 1.192,00**, mas pode ser alterado na interface.

### Hospedagem no Rio de Janeiro

Quando aplicável, o adicional por noite/dia de hospedagem usa a seguinte faixa:

| Noites/dias | Valor por noite/dia |
|---|---:|
| 1º ao 4º | R$ 10,00 |
| 5º | R$ 9,00 |
| 6º ao 7º | R$ 7,50 |
| A partir do 8º | R$ 0,00 |

### Despesas e saldo

```text
Despesas = hotel total + deslocamento local + alimentação total + adicional do Rio de Janeiro
Valor líquido = total das diárias + adicional de deslocamento - desconto do auxílio-alimentação
Saldo = valor líquido - despesas
```

O valor máximo sugerido por noite de hotel é calculado com base no restante dos recursos após descontar deslocamento, alimentação e adicional do Rio de Janeiro.

## Executar localmente

Não há etapa de compilação. Para executar:

```bash
git clone https://github.com/apbcastro/Diarinha.git
cd Diarinha
python3 -m http.server 8000
```

Acesse `http://localhost:8000` no navegador.

Também é possível abrir `index.html` diretamente, embora alguns navegadores possam tratar permissões de área de transferência de maneira diferente nesse modo.

## Publicação no GitHub Pages

1. Acesse **Settings** do repositório.
2. Entre em **Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch `main` e a pasta `/ (root)`.
5. Salve e aguarde a publicação.

## Desenvolvimento

Arquivos adicionais não são necessários para alterar o projeto. Faça ajustes diretamente em `index.html` e valide a interface em navegador.

## Autor

Desenvolvido pelo Servidor **André Peres Barbosa de Castro**, Tecnologista no Ministério da Saúde.
