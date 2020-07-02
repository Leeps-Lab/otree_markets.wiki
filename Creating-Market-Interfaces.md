# Creating Market Interfaces with oTree Markets

oTree Markets comes with a set of Javascript components which make it easy to quickly construct interfaces for market experiments. These components are Polymer.js webcomponents which can be easily dropped into any HTML page. While it's definitely not necessary to use Polymer.js to build your interface,  its data binding features may make some parts of the interface construction process easier. To learn more about Polymer, check out its docs [here](https://polymer-library.polymer-project.org/3.0/docs/devguide/feature-overview).

All of oTree Markets' helper Polymer elements are listed below. To see a complete interface constructed with these elements, check out LEEPS' reference [single asset market](https://github.com/Leeps-Lab/otree_single_asset_market/blob/master/static/otree_single_asset_market/single_asset_text_interface.js) and [multiple asset market](https://github.com/Leeps-Lab/otree_multiple_asset_market/blob/master/static/otree_multiple_asset_market/multiple_asset_text_interface.js) implementations.

## Table of Contents

* [disable-interface-overlay](#disable-interface-overlay)
* [event-log](#event-log)
* [order-list](#order-list)
* [trade-list](#trade-list)
* [simple-modal](#simple-modal)

## disable-interface-overlay

This component automatically grays out the screen before and after the round has started. This prevents players from interacting with the interface when not actively playing.

To use this component, just include it somewhere on your page. That's it! It'll use [redwood-period](https://github.com/Leeps-Lab/otree-redwood/wiki/Webcomponents#redwood-period) to determine when the round starts and when it ends, adding and removing the gray overlay appropriately.

## event-log

## order-list

## trade-list

## simple-modal