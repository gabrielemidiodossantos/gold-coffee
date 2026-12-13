Caderno de Preparos (app offline para Android)

Jeito rápido
  Abra o index.html no Chrome do celular. Se o app avisar que "este modo de abertura não salva dados",
  use o jeito recomendado abaixo (ou exporte o backup sempre antes de fechar).

Jeito recomendado (vira um app com ícone, 100% offline depois de instalado)
  1. Publique esta pasta inteira em qualquer endereço HTTPS (ex.: GitHub Pages).
  2. Abra o endereço uma vez no Chrome do Android e toque em "Instalar app".
  3. Pronto: abre pelo ícone, funciona sem internet e os dados ficam só no aparelho.

Backup
  Mais > Baixar backup gera um .json com tudo. Importar backup restaura ou mescla.
  Mais > Preparos / Despejos / Avaliações em CSV exporta para análise.
  O backup inclui receitas, experimentos e a fila de consumo.

Seus cafés
  O app começa vazio. Para carregar a sua lista, abra Mais > Importar backup, escolha o arquivo
  caderno-preparos-meus-cafes.json e toque em "Mesclar com os dados atuais".
  Esse arquivo não faz parte da pasta publicada: guarde-o só com você.

Congelamento e descanso padronizado
  No cadastro do café há "Congelado em" e "Descongelado em" (ou os botões "Congelei hoje" /
  "Descongelei hoje" na página do café). Dias padronizados = dias fora do freezer + dias no
  freezer / 14. Porções separadas e congeladas em outra data: cadastre como outro café.

Despejos
  O cronômetro marca início e fim de cada despejo; a espera até o próximo e a drenagem final
  são calculadas. Vazão (ml/s) = água do despejo / duração, com 1 g = 1 ml. Cada despejo pode
  ter a própria temperatura; em branco, vale a da receita.

Atualizar a versão publicada
  Substitua os arquivos no GitHub (index.html e sw.js mudaram). Os dados no celular não são
  apagados. Se o app instalado não mostrar a novidade, feche e abra de novo.

Novidades da versão 4
  Receitas (Mais > Receitas): pesos, temperaturas e horários-alvo. No preparo, o cronômetro bipa
  e vibra na hora de começar e de parar cada despejo; o preparo salvo mostra planejado × real.
  Lembretes de prova: 5, 12 e 20 min depois do fim da drenagem (ajustável em Mais). Funcionam com
  o app aberto; com permissão, também viram notificação enquanto o app está em segundo plano.
  Experimentos às cegas (aba Análise): fatores, códigos de 3 dígitos, ordem de prova sorteada a
  cada rodada; a identidade aparece quando todas as notas forem dadas.
  Fila de consumo (Cafés > Fila de consumo): previsão por g/dia e aviso de tirar do freezer na
  véspera. O arquivo .ics leva esse aviso para um app de agenda.
  Janela de descanso por torra, em dias padronizados (ajustável em Mais e por café).
  Gráficos, notas pela roda de sabores, busca e filtros na lista, e Desfazer ao excluir.
