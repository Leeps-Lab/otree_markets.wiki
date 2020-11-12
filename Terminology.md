# Terminology

This page gives definitions for some common terms that are used on this wiki.

## Participant Code

The participant code (commonly shortened to "pcode") is a unique string that is assigned to each participant in your experiment. This unique code is automatically provided by oTree. You can access this code for a specific player object in Python backend with `Player.participant.code`. On the frontend, the participant code for the current player can be accessed from otree-redwood's [otree-constants](https://github.com/Leeps-Lab/otree-redwood/wiki/Webcomponents#otree-constants) `participantCode` property.

oTree Markets uses these participant codes to identify players in a trading session. Every Order object is saved with an associated participant code to identify which player submitted that order.

## Settled/Available Holdings