<a href="https://andrefecury.github.io/Aqualerta/"><img src=".github/readme/hero.svg" width="100%" alt="AquaAlerta: cena pixelada de um rio amazônico à noite, com chuva, régua de nível, uma palafita e um sino de alerta piscando." /></a>

<img src=".github/readme/ficha.svg" width="100%" alt="Ficha do projeto: versão 4.13.0, plataforma Android, backend Supabase, fase alfa, idioma português do Brasil." />

<p align="center">
  <a href="https://andrefecury.github.io/Aqualerta/"><img src=".github/readme/btn-site.svg" width="31%" alt="Site do AquaAlerta e download do APK" /></a>
  <a href="https://andrefecury.github.io/Aqualerta/privacidade.html"><img src=".github/readme/btn-privacidade.svg" width="31%" alt="Política de privacidade" /></a>
  <a href="mailto:aquaalerta.app@gmail.com"><img src=".github/readme/btn-email.svg" width="31%" alt="E-mail: aquaalerta.app@gmail.com" /></a>
</p>

## <img src=".github/readme/ic-sobre.svg" height="32" align="absmiddle" alt="" /> Sobre

O **AquaAlerta** é um aplicativo Android que acompanha o **nível dos rios**, a **chuva**, a **água vista do espaço** e a **qualidade do ar** em municípios da Amazônia, e avisa no celular quando há risco de cheia, de alagamento ou de ar ruim.

Ele nasceu de uma ideia simples: quem mora perto do rio já sabe olhar a água, mas nem sempre tem os números certos na hora certa. O app junta dados públicos de várias fontes, confere um contra o outro e mostra o resultado em um mapa e em avisos curtos, em português.

> **Fase alfa.** O app está em teste com poucas pessoas e muda toda semana. Os avisos são automáticos e **não substituem a Defesa Civil**. Em emergência, ligue **199** (Defesa Civil) ou **193** (Bombeiros).

## <img src=".github/readme/ic-problema.svg" height="32" align="absmiddle" alt="" /> O problema

A Amazônia vive dois extremos no mesmo ano: o rio **sobe** e alaga bairros inteiros, e depois **baixa**, e a seca vem acompanhada de queimadas e fumaça. Os dados existem, mas ficam espalhados:

| O que importa | Onde está | O que falta |
|---|---|---|
| Quanto o rio subiu | Estações da ANA e cotas do SGB | Alguém que compare com a cota de alerta e avise |
| Se está chovendo forte agora | Pluviômetros do CEMADEN | Um aviso em minutos, e não no dia seguinte |
| Se a água já passou do leito | Imagens de radar do Sentinel-1 | Uma leitura que uma pessoa comum entenda |
| Se o ar está ruim | Sensores locais e modelos de satélite | Um número honesto, que diga quando **não** há medição |

## <img src=".github/readme/ic-recursos.svg" height="32" align="absmiddle" alt="" /> O que o app faz

| Recurso | Na prática |
|---|---|
| **Nível dos rios** | Leituras da ANA a cada 30 minutos, comparadas às cotas de alerta e de inundação do SGB |
| **Chuva** | Pluviômetros do CEMADEN, com aviso de chuva forte em poucos minutos |
| **Água por satélite** | Detecção de água aberta em imagens de radar (Copernicus, Sentinel-1), que enxergam através das nuvens |
| **Qualidade do ar** | Índice IQAr (Conama 506/2024) com medição de sensores locais e, quando falta sensor, estimativa de modelo claramente marcada |
| **Mapa** | Regiões monitoradas, estações e níveis de risco sobre mapa de ruas |
| **Avisos no celular** | Notificações das regiões que a pessoa escolhe seguir, via Firebase Cloud Messaging |
| **Conta** | Entrada com e-mail e senha ou com Google; exclusão de conta dentro do app |
| **Atualização** | O app avisa quando há versão nova e baixa o APK pelo site |

### <img src=".github/readme/ic-regioes.svg" height="32" align="absmiddle" alt="" /> Regiões

O monitoramento de rio e chuva segue os municípios cadastrados no banco (`monitored_regions`). A qualidade do ar por **sensor** começou por **Manaus** e **Porto Velho**; as demais regiões mostram o modelo de satélite, sempre identificado como estimativa.

## <img src=".github/readme/ic-arquitetura.svg" height="32" align="absmiddle" alt="" /> Arquitetura

<img src=".github/readme/pipeline.svg" width="100%" alt="Arquitetura: sete fontes de dados alimentam o Supabase, que agenda, valida e calcula; as saídas são notificações FCM, o app Flutter e o site com o APK." />

O caminho de um dado, do rio ao celular:

1. **Coleta agendada.** O `pg_cron` dispara, dentro do próprio banco, a busca de cada fonte (nível do rio, chuva, satélite, ar, focos de queimada).
2. **Edge Functions.** Três funções em Deno cuidam do que precisa falar com o mundo de fora: `satelite-ingest`, `chuva-cemaden` e `push-alertas`.
3. **PostgreSQL com PostGIS.** As leituras caem em tabelas com geometria, então perguntas como "quais focos de calor estão a 100 km desta região?" viram uma consulta.
4. **Regras no banco.** Validação do ar, cálculo do índice e decisão de aviso vivem em funções SQL versionadas em migrações, e cada uma tem teste.
5. **Saídas.** O app Flutter lê as funções públicas (`ar_agora()`, `ar_resumo()` e outras); o FCM leva o aviso ao celular; o site hospeda a página, a política de privacidade e o `versao.json` que o app consulta para se atualizar.

Há também um vigia de fora do Supabase (GitHub Actions, a cada 30 minutos) que chama a função de saúde das fontes e avisa o dono por e-mail quando algo para de chegar.

## <img src=".github/readme/ic-ar.svg" height="32" align="absmiddle" alt="" /> Qualidade do ar

<img src=".github/readme/iqar.svg" width="100%" alt="Escala do IQAr em cinco níveis: N1 boa, N2 moderada, N3 ruim, N4 muito ruim e N5 péssima, de ardósia a violeta escuro." />

O índice do app é o **IQAr brasileiro** (MMA, Orientação Técnica de 10/01/2025, Resolução Conama 506/2024), **não** o AQI americano. Isso importa: o mesmo ar recebe números diferentes nos dois sistemas, e comparar o app com sites internacionais sem saber disso leva a conclusões erradas.

- **Poluentes e médias.** MP2,5 e MP10 em média de 24 horas, ozônio e CO em 8 horas, NO₂ em 1 hora. Vale o maior índice entre eles.
- **Medição local.** Sensores do OpenAQ entram por uma cadeia que descarta leitura incompleta, calcula o NowCast e só então vira "agora".
- **Modelo.** Quando não há sensor, o app usa o modelo CAMS (Copernicus) via Open-Meteo, e os focos de calor do INPE para contextualizar fumaça. Isso é **estimativa** com grade de dezenas de quilômetros, não a medição da rua de ninguém.
- **Validação.** O banco compara sensor e modelo hora a hora e guarda o resultado, para saber o quanto cada fonte merece confiança antes de ela virar aviso.

## <img src=".github/readme/ic-honestidade.svg" height="32" align="absmiddle" alt="" /> Honestidade antes de precisão

Um alerta que erra uma vez perde a confiança de quem o recebe. Por isso o app prefere **admitir o que não sabe**:

<img src=".github/readme/honestidade.svg" width="100%" alt="Dois estados do cartão de ar: com o sensor em dia, a manchete mostra a medição; com o sensor parado, mostra sem medição e a hora da última leitura em vez de um número velho." />

<sub>Os valores do desenho são exemplos.</sub>

- **Sensor em dia:** a manchete vem da medição do sensor. Com um sensor só na região, ela aparece como **sinal isolado**.
- **Sensor parado:** o cartão mostra **"sem medição"** e a hora da última leitura. Nunca um número antigo com cara de atual.
- **Estimativa sempre rotulada:** quando o número vem do modelo, o texto diz "estimativa".
- **Previsão de 48 horas oculta** até ser validada contra medições reais.
- **Aviso por sensor desligado** até a validação com dados reais fechar. O caminho do aviso funciona de ponta a ponta e é testado; ele só não está ligado para o público.

Essa linha foi traçada depois de um caso real: o cartão mostrava "moderada, 80" enquanto sites de referência mostravam ar bem pior. O número vinha de um modelo e não avisava que era estimativa. O [replay do caso](aqualerta_app/docs/ar-replay-26-11.md) mostra o que cada versão do app exibiria.

## <img src=".github/readme/ic-stack.svg" height="32" align="absmiddle" alt="" /> Inventário

<img src=".github/readme/stack.svg" width="100%" alt="Inventário de tecnologias: Flutter, Dart, Supabase, PostgreSQL, PostGIS, pg_cron, Deno, Firebase FCM, flutter_map, BLoC, go_router, get_it, OpenAQ, Open-Meteo, CAMS, Sentinel-1, GitHub Pages e GitHub Actions." />

| Camada | Escolha | Por quê |
|---|---|---|
| App | Flutter e Dart | Um código só para o Android de hoje e para o que vier depois |
| Estado e rotas | `flutter_bloc`, `go_router`, `get_it` | Estado previsível e testável; redirecionamento automático de login |
| Mapa | `flutter_map` | Sem chave obrigatória: CARTO (ruas), OpenTopoMap (terreno) e EOX Sentinel-2 (satélite); o MapTiler entra como opção, com a chave entregue pelo Supabase depois do login |
| Backend | Supabase (PostgreSQL, PostGIS, Auth, Realtime) | Banco geográfico pronto, com autenticação e plano gratuito |
| Agenda | `pg_cron` | A coleta mora no banco, ao lado dos dados que ela alimenta |
| Funções | Edge Functions (Deno) | Só o que precisa falar com serviços de fora |
| Push | Firebase Cloud Messaging | Aviso chega com o app fechado |
| Distribuição | GitHub Pages | Site, política de privacidade e `versao.json` do atualizador |

## <img src=".github/readme/ic-banco.svg" height="32" align="absmiddle" alt="" /> Banco de dados

O esquema base (`aqualerta_app/supabase/schema.sql`) tem as tabelas de pessoas, regiões e eventos:

| Tabela | Guarda |
|---|---|
| `user_profiles` | Perfil de cada pessoa |
| `monitored_regions` | Regiões monitoradas, com geometria e centro |
| `user_monitored_regions` | Quais regiões cada pessoa segue |
| `flood_events` | Eventos de cheia detectados |
| `alerts` e `alert_deliveries` | Avisos emitidos e a quem foram entregues |
| `hydro_stations` e `hydro_readings` | Estações hidrológicas e suas leituras |

Sobre ele, **29 migrações** em `aqualerta_app/supabase/migrations/` (nomeadas por data) acrescentam chuva, satélite, push, saúde das fontes e todo o módulo de ar (`openaq_*`, `ar_*`). As migrações recentes trazem no cabeçalho o que mudam e como desfazer.

## <img src=".github/readme/ic-testes.svg" height="32" align="absmiddle" alt="" /> Testes

<img src=".github/readme/numeros.svg" width="100%" alt="Números do projeto: 222 testes em Dart, 36 suítes de teste SQL, 29 migrações, 3 funções edge e 7 fontes de dados." />

- **Dart:** `flutter test`, dentro de `aqualerta_app/`. Cobre as regras do índice, o texto dos avisos, o mapa, o atualizador e as telas.
- **SQL:** os arquivos de `aqualerta_app/supabase/tests/` rodam num PostGIS local, com um esqueleto mínimo do Supabase (`stub_base.sql`) e **dados inventados**. Cada arquivo lista no topo, em ordem, quais migrações aplicar antes dele.
- **Regra do projeto:** migração de produção só entra com teste e com plano de desfazer.

## <img src=".github/readme/ic-instalar.svg" height="32" align="absmiddle" alt="" /> Instalar

**Para usar:** abra o [site do AquaAlerta](https://andrefecury.github.io/Aqualerta/) no celular Android e baixe o APK. O Android vai pedir para permitir a instalação de fora da loja. Depois disso o próprio app avisa quando houver versão nova.

**Para rodar o código:**

```bash
git clone https://github.com/AndreFecury/aqualerta.git
cd aqualerta/aqualerta_app
flutter pub get

flutter run \
  --dart-define=SUPABASE_URL=https://SEU_PROJETO.supabase.co \
  --dart-define=SUPABASE_ANON_KEY=SUA_ANON_KEY
```

| Preciso de | Para quê |
|---|---|
| Flutter com Dart 3.3 ou mais novo | Compilar o app |
| Projeto Supabase próprio (plano gratuito serve) | Aplicar `schema.sql` e as migrações, na ordem das datas |
| `SUPABASE_URL` e `SUPABASE_ANON_KEY` | Passadas por `--dart-define`; **nunca** coloque chave no código |
| `google-services.json` do seu projeto Firebase | Só se quiser push; sem ele o app roda sem notificações |
| `MAPTILER_KEY` (opcional) | Mapas com mais detalhe em build local; sem ela o app usa os mapas gratuitos |
| `GOOGLE_WEB_CLIENT_ID` (opcional) | Entrar com Google |
| Fontes Space Grotesk e JetBrains Mono em `assets/fonts/` | Tipografia do app (veja `aqualerta_app/README.md`) |

## <img src=".github/readme/ic-arquitetura.svg" height="32" align="absmiddle" alt="" /> Estrutura do repositório

```text
aqualerta/
├── aqualerta_app/            app Flutter e backend
│   ├── lib/
│   │   ├── app/              raiz do app, rotas e telas
│   │   ├── core/             domínio (ar, severidade, satélite), dados, avisos, atualizador
│   │   ├── features/         mapa, alertas, regiões, configurações
│   │   └── shared/           tema e componentes
│   ├── supabase/
│   │   ├── schema.sql        esquema base
│   │   ├── migrations/       29 migrações por data
│   │   ├── functions/        satelite-ingest, chuva-cemaden, push-alertas
│   │   └── tests/            suítes SQL
│   ├── test/                 testes em Dart
│   ├── tool/                 publicar versão, backup, scripts de apoio
│   └── docs/                 planos, fontes e decisões
├── docs/                     site (GitHub Pages) e política de privacidade
└── .github/                  vigias agendados e as artes deste README
```

## <img src=".github/readme/ic-roadmap.svg" height="32" align="absmiddle" alt="" /> Roadmap

- [x] Nível dos rios, chuva e água por satélite, com avisos por região
- [x] Login, regiões seguidas e notificações push
- [x] Qualidade do ar por IQAr, com modelo e sensores locais
- [x] Cartão de ar que admite "sem medição" em vez de mostrar número velho
- [x] Atualização do app pelo site, com verificação do arquivo
- [x] Vigia de saúde das fontes, com e-mail quando algo para
- [ ] Mais sensores de ar locais, para cobrir melhor Manaus e outras cidades
- [ ] Ligar o aviso de ar por sensor, depois da validação com medições reais
- [ ] Mostrar a previsão de 48 horas quando ela passar na validação
- [ ] Publicar na loja de aplicativos, depois da fase alfa

## <img src=".github/readme/ic-sobre.svg" height="32" align="absmiddle" alt="" /> Documentação

| Documento | Assunto |
|---|---|
| [`plano-qualidade-do-ar.md`](aqualerta_app/docs/plano-qualidade-do-ar.md) | Plano do módulo de ar |
| [`ar-fonte.md`](aqualerta_app/docs/ar-fonte.md) | Fontes escolhidas, cotas e limites conhecidos |
| [`ar-aviso-sensor-parado.md`](aqualerta_app/docs/ar-aviso-sensor-parado.md) | O que fazer com o aviso quando o sensor para |
| [`ar-replay-26-11.md`](aqualerta_app/docs/ar-replay-26-11.md) | Replay do caso que mudou o cartão de ar |
| [`satelite-fonte.md`](aqualerta_app/docs/satelite-fonte.md) | Detecção de água com Sentinel-1 |
| [`plano-saude-e-teste.md`](aqualerta_app/docs/plano-saude-e-teste.md) | Vigia de saúde e aviso de teste |
| [`checklist-celular.md`](aqualerta_app/docs/checklist-celular.md) | Roteiro para testar no celular |

## <img src=".github/readme/ic-privacidade.svg" height="32" align="absmiddle" alt="" /> Privacidade e créditos

O app é gratuito, sem anúncios. Os dados que ele guarda e o que fazer para apagá-los estão na [política de privacidade](https://andrefecury.github.io/Aqualerta/privacidade.html).

Os dados vêm de fontes públicas e abertas: **ANA** e **SGB** (nível dos rios), **CEMADEN** (chuva), **Copernicus** (Sentinel-1 e CAMS), **Open-Meteo** (modelo de ar, CC BY 4.0), **INPE Queimadas** (focos de calor), **OpenAQ** (sensores de ar), **OpenStreetMap**, **CARTO**, **OpenTopoMap** e **EOX Sentinel-2 cloudless** (mapas, este último sob CC BY-NC-SA 4.0). Obrigado a quem mantém esses dados abertos.

## <img src=".github/readme/ic-contato.svg" height="32" align="absmiddle" alt="" /> Contato

Dúvida, sugestão ou erro no app: [aquaalerta.app@gmail.com](mailto:aquaalerta.app@gmail.com).

Feito por [André Fecury](https://github.com/AndreFecury), em Manaus.

<sub>Artes em pixel art feitas sob medida para este projeto, geradas como SVG animado.</sub>


<sub>© 2026 AquaAlerta. Todos os direitos reservados. Os dados exibidos pertencem às suas fontes e seguem os termos de cada uma.</sub>
