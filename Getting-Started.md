# Getting Started with oTree Markets

Before starting with oTree Markets, you should ensure you have a solid understanding of oTree's core concepts. In particular, understanding oTree's Model hierarchy (Session, Subsession, Group, Player, Participant) will make things much easier. Check out the oTree [docs](https://otree.readthedocs.io/en/latest/conceptual_overview.html#conceptual-overview) for more information.

Consider reading through the [Terminology](./Terminology) and [Gotchas](./Gotchas) pages before starting with oTree Markets. They contain some useful basic information that'll help you as you work your way through this wiki.

For instructions on installing oTree Markets, view the [Installation](./installation) page

To use oTree Markets, your `Subsession`, `Group` and `Player` models should subclass the base models in `otree_markets.models` instead of the usual oTree ones. You change the configuration of your market by overriding methods on these base classes. The only required settings are `asset_endowment` and `cash_endowment` on `Player`. These set the initial amount of cash and asset that each player is given.

```python
from otree.api import (
    models, BaseConstants
)
from otree_markets import models as markets_models

class Constants(BaseConstants):
    name_in_url = 'my_market_app'
    players_per_group = None
    num_rounds = 1


class Subsession(markets_models.Subsession):
    pass


class Group(markets_models.Group):
    pass


class Player(markets_models.Player):

    def asset_endowment(self):
        return 10
    
    def cash_endowment(self):
        return 100
```

These models have many other features such as multiple assets and allowing short selling. For a complete description of all available options, check out the [Models API Reference](./Models-API-Reference).

Your pages should inherit from `otree_markets.pages.BaseMarketPage`:

```python
from otree_markets.pages import BaseMarketPage

class Market(BaseMarketPage):
    pass

page_sequence = [Market]
```

Lastly, use the `trader-state` webcomponent on the frontend to allow your players to communicate with the market. For this component to work correctly, you need to make sure your market templates extend "otree_markets/Page.html". This webcomponent provides methods `enter_order`, `cancel_order` and `accept_order`. These allow players to interact with the market. Additionally, it emits events  `confirm-order-enter`, `confirm-order-cancel` and `confirm-trade` when these events occur in the market. A basic proof-of-concept example:

```django
{% extends "otree_markets/Page.html" %}
{% load otree static %}

{% block title %}
    Market
{% endblock %}

{% block scripts %}
    <script type="module" src="/static/otree_markets/trader_state.js"></script>
    <script>
    window.addEventListener('load', () => {
        const state = document.getElementById('state');
        const price_input = document.getElementById('price');
        const volume_input = document.getElementById('volume');

        state.addEventListener('confirm-order-enter', event => {
            const order = event.detail;
            console.log(`player ${order.pcode} entered a ${order.is_bid ? 'bid' : 'ask'} at price ${order.price} with volume ${order.volume}`);
        });

        state.addEventListener('confirm-trade', event => {
            const trade = event.detail;
            const taking_order = trade.taking_order;
            const making_orders = trade.making_orders;

            console.log(`player ${taking_order.pcode} traded ${taking_order.traded_volume} units with these players:
            ${making_orders.map(e => `${e.pcode}: ${e.traded_volume} units at price ${e.price}`).join('\n')}`);
        });

        const on_click = event => {
            const is_bid = event.target.value == 'bid';
            const price = parseInt(price_input.value);
            const volume = parseInt(volume_input.value);
            state.enter_order(price, volume, is_bid, 'A');
        }

        document.getElementById('bid_button').addEventListener('click', on_click);
        document.getElementById('ask_button').addEventListener('click', on_click);
    });
</script>
{% endblock %}

{% block content %}

    <trader-state
        id="state"
    ></trader-state>

    <div>
        <input type="number" id="price">
        <label for="price">Price</label>
    </div>
    <div>
        <input type="number" id="volume">
        <label for="volume">Volume</label>
    </div>
    <div>
        <button type="button" id="bid_button" value="bid">Enter Bid</button>
        <button type="button" id="ask_button" value="ask">Enter Ask</button>
    </div>

{% endblock %}
```

The `trader-state` webcomponent is the only frontend component required to use oTree Markets. However, oTree Markets comes with a set of other webcomponents which make the task of building market interfaces much simpler. For a more detailed description of oTree Markets' frontend tools, check out [Creating Market Interfaces](./Creating-Market-Interfaces).