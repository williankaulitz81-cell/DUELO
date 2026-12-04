# DUELO — biblioteca de modelos 3D

Esta pasta contém o catálogo curado em `catalog.json`.

## Categorias
- `buildings`: construções industriais, módulos, chaminés e tanques.
- `vehicles`: carros, SUVs, veículos de serviço e emergência.
- `props`: barris, caixas, bancos, luminárias e cercas.
- `nature`: árvores, rochas e vegetação.

## Origem e licença
Os modelos foram selecionados da [Shooter Asset Library](https://github.com/Touhid-HZ/shooter-asset-library), que declara os assets como CC0 1.0. Os autores originais incluem Kenney e Quaternius. Consulte o repositório de origem e seu arquivo de licença antes de redistribuir ou modificar assets.

## Estado desta pasta
`catalog.json` é um índice de URLs para os arquivos GLB e previews hospedados no repositório de origem. **Os arquivos GLB ainda não foram copiados para este repositório.** O ambiente de edição atual não conseguiu transferir os binários diretamente. O catálogo, portanto, não significa que os modelos já estejam disponíveis offline nem que já apareçam no editor do jogo.

Para integração no DUELO, o editor deverá carregar o GLB selecionado com GLTFLoader e criar/ajustar colisores separadamente. Recomenda-se baixar os modelos usados para uma pasta local do projeto antes de depender deles em produção, evitando indisponibilidade do repositório externo.
