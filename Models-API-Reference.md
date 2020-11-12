# API Reference for oTree Markets Models

To use oTree Markets, your oTree Models (`Subsession`, `Group` and `Player`) should inherit from the models defined in `otree_markets.models`. These models are responsible for communication between the frontend and the exchange. They have several methods and properties that can be overwritten to control the behaviour of your experiment. A complete reference for these models is given below.

## models.Subsession

**Methods:**

* `asset_names(self)`
    * This method defines the asset names used by your experiment. The default behavior is to trade with only a single asset (named "A"). To enable a multiple-asset trading environment, you should override this method to return a list of strings where each string is the name of an asset being traded. One exchange will be created for each named asset, for each group.

* `create_exchanges(self)`
    * This method is called when the session is created and is responsible for creating the exchange objects for each named asset. You shouldn't need to overwrite this method, but if you wanted to create extra exchanges for some reason this is where you can do it.

* `creating_session(self)`
    * This method is built into oTree. It's called when the session is created and is a good place to set up your experiment before it starts. I only include it here to point out that oTree Markets overrides the default oTree method, so if you override `creating_session`, you'll have to make sure to call `super().creating_session()`


## models.Group

**Properties:**

* `exchange_class`
    * This property refers to the class used to instantiate the exchange objects used for trading. By default, it references `otree_markets.exchange.cda_exchange.CDAExchange`. If you want to use a different exchange format, you should subclass `otree_markets.exchange.base.base_exchange` and set `exchange_class` to your subclassed exchange.

* `exchanges`
    * This property is a Django [Manager](https://docs.djangoproject.com/en/3.1/topics/db/managers/) which references all the exchanges associated with this group. You can use it to query for exchange objects. For example, to get an iterator of all exchange objects you can use `self.exchanges.all()`. Or, to get the exchange object for a specific asset you can use `self.exchanges.get(asset_name='my_asset_name')`. Check the Django docs for a more complete description of how database queries work.

**Methods:**

* `get_remaining_time(self)`
    * This method returns the total amount of time remaining in the session in seconds.

* `get_player(self, pcode)` 
    * This method takes a participant code and returns the Player object for that participant in this group. This method can be overridden to return `None` for certain participant codes. If None is returned, the system will not attempt to access any Player objects associated with that participant code. This can be useful for trading bots which place orders and make trades, but are not associated with an actual player.

* `_on_enter_event(self, event)`
    * This method is the entry point for enter messages sent by the frontend. Its parameter `event` is an oTree redwood [Event](https://github.com/Leeps-Lab/otree-redwood/wiki/Output#redwood-event-model). The value of this Event is a dict containing the properties of the entered order. You can see the format of this dict in [message_types.txt](https://github.com/Leeps-Lab/otree_markets/blob/master/message_types.txt). An important point is that this method is called before the order is submitted to the exchange. By default, this method just calls `Player.check_available` to check whether the player has enough cash/asset to submit the order and sends an error if not. If the player can enter the order, it calls `exchange.enter_order` on the appropriate exchange object to enter it. You can override this method to add additional conditions to players