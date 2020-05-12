# Getting Started with oTree Markets

oTree Markets depends on otree-redwood. Instructions for installing redwood can be found [here](https://otree-redwood.readthedocs.io/en/latest/). After installing redwood, clone this repo into your oTree project folder and install it by adding 'otree_markets' to `INSTALLED_APPS` in `settings.py`.

To use oTree Markets, import its models module into your models.py and subclass `Constants`, `Subsession`, `Group` and `Player`. Set `name_in_url` on `Constants` to the name of your app, and set the `constants` attribute on `Subsession` to `Constants`. For example:

```python
from otree_markets import models as markets_models

class Constants(markets_models.Constants):
    name_in_url = 'my_market_app'


class Subsession(markets_models.Subsession):
    constants = Constants


class Group(markets_models.Group):
    pass


class Player(markets_models.Player):
    pass
```

In `pages.py`, you should import oTree markets' pages module and subclass `BaseMarketsPage` for any page that will have a market on it. For example:

```python
from otree_markets import pages as markets_pages

class Market(markets_pages.BaseMarketPage):
    pass

page_sequence = [Market]
```

Lastly, use the `trader_state` webcomponent on the frontend to allow your players to communicate with the market. For this component to work correctly, you need to make sure your market templates extend "otree_markets/Page.html". This webcomponent provides methods `enter_order`, `cancel_order` and `accept_order`. These allow players to interact with the market. Additionally, it emits events  `confirm-order-enter`, `confirm-order-cancel` and `confirm-trade` when these events occur in the market. An extremely basic example template:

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