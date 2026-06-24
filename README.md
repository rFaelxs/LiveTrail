# 🛰️ LiveTrail

> Sistema de rastreamento de entregas em tempo real — inspirado em apps como iFood e UberEats — construído com Laravel, WebSockets e geolocalização.

LiveTrail acompanha a posição de um entregador e atualiza o mapa do cliente instantaneamente, sem a necessidade de recarregar a página. O projeto explora broadcasting em tempo real, arquitetura de dados geoespaciais e a diferença entre dados efêmeros (posição atual) e dados duráveis (histórico de rota).

---

## ✨ Funcionalidades

- 📍 Recebimento contínuo da localização do entregador via API
- ⚡ Atualização do mapa do cliente em tempo real via WebSockets (sem polling)
- 🗺️ Visualização da rota no mapa com Google Maps
- 🧭 Histórico de trajeto persistido de forma otimizada (sem sobrecarregar o banco)
- ⏱️ Cálculo de ETA (tempo estimado de chegada)
- 🔔 Geofencing: aviso automático quando o entregador está próximo do destino
- 🔐 Canais privados — apenas cliente e entregador do pedido têm acesso ao rastreamento

---

## 🧠 Motivação

Este projeto nasceu da vontade de entender como aplicativos de delivery conseguem mostrar a posição de um entregador se movendo suavemente no mapa em tempo real. Na prática, isso significa estudar a fundo broadcasting via WebSockets, autorização de canais privados, e as decisões de arquitetura por trás de dados que mudam a cada poucos segundos (posição atual) versus dados que precisam ser preservados de forma duradoura (histórico de rota).

---

## 🛠️ Stack utilizada

- **PHP 8.3** + **Laravel 11**
- **Laravel Reverb** — servidor de WebSockets nativo do Laravel, usado para o broadcasting em tempo real
- **Laravel Echo** — consumo dos eventos no front-end
- **Redis** — armazenamento da posição atual de cada entregador (dado efêmero, de leitura/escrita rápida)
- **MySQL/PostgreSQL** — persistência de pedidos e histórico de rota
- **Google Maps JavaScript API** — renderização do mapa, marker do entregador e cálculo de rota/ETA
- **Docker + Laravel Sail** — ambiente de desenvolvimento

---

## 🚀 Como rodar o projeto localmente

### Pré-requisitos

- [Docker](https://www.docker.com/) e Docker Compose instalados
- Composer (apenas para a instalação inicial, caso não use o instalador via Docker)
- Uma chave de API do Google Maps ([obtenha aqui](https://console.cloud.google.com/google/maps-apis))

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/seu-usuario/livetrail.git
cd livetrail

# 2. Copie o arquivo de variáveis de ambiente
cp .env.example .env

# 3. Instale as dependências via Docker (sem precisar de PHP local)
docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    laravelsail/php83-composer:latest \
    composer install --ignore-platform-reqs

# 4. Suba os containers (app, mysql, redis, queue worker, reverb)
./vendor/bin/sail up -d

# 5. Gere a chave da aplicação
./vendor/bin/sail artisan key:generate

# 6. Rode as migrations e seeders
./vendor/bin/sail artisan migrate --seed

# 7. Compile os assets do front-end (inclui Echo + config do Google Maps)
./vendor/bin/sail npm install
./vendor/bin/sail npm run dev

# 8. Acesse
# http://localhost
```

### Subindo o servidor de WebSockets (Reverb)

Em um terminal separado, mantenha o Reverb rodando:

```bash
./vendor/bin/sail artisan reverb:start
```

---

## ⚙️ Configuração

Edite o `.env` com as credenciais necessárias:

```env
# Google Maps
GOOGLE_MAPS_API_KEY=sua-chave-aqui

# Laravel Reverb (broadcasting)
BROADCAST_CONNECTION=reverb
REVERB_APP_ID=
REVERB_APP_KEY=
REVERB_APP_SECRET=
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http

# Redis (posição atual dos entregadores)
REDIS_HOST=redis
REDIS_PORT=6379
```

---

## 📁 Estrutura do projeto (visão geral)

```
app/
├── Http/Controllers/Api/LocationController.php   # Recebe e processa coordenadas
├── Events/LocationUpdated.php                     # Evento de broadcasting
├── Actions/CalculateDistance.php                  # Fórmula de Haversine
├── Actions/UpdateCourierLocation.php               # Lógica de Redis + throttle do histórico
├── Models/
│   ├── Order.php
│   └── LocationHistory.php
└── routes/
    └── channels.php                                # Autorização dos canais privados (order.{id})

resources/js/
└── echo.js                                          # Configuração do Laravel Echo
```

---

## 🗺️ Roadmap

- [ ] Modelagem de dados (pedidos, histórico de rota)
- [ ] API de recebimento de localização com throttle de histórico
- [ ] Broadcasting em tempo real via Laravel Reverb
- [ ] Mapa com marker dinâmico (Google Maps)
- [ ] Cálculo de ETA
- [ ] Geofencing (aviso de proximidade do destino)
- [ ] Perfis distintos para cliente e entregador

Acompanhe o board completo em [GitHub Projects](#).

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
