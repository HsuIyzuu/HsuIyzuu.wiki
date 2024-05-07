## Bought

- limit order

固定的买入/卖出价，不能保证成交

- midprice

bid<**midprice**<ask

买入的最高价|卖出的最低价

- limit if touched

适用高频、量化、趋势

设置limit price-所出的执行价格（低点）

设置trigger price-观察位置（近期高点）

- market

以市价交易

## Sold

- stop

中止损价

- stop limit

避免【设置了stop为98，收市为99，开盘是90，此时STOP ORDER执行卖出，结果之后涨到了96】，此时【设置stop limit为95】，则【涨到95才会执行STOP】

- market if touched

设置trigger price-只要达到就会尽快成交

- market on close（尾市）

在closing time以市场价成交

- trail（保护profit）

【设置trail为5，买入价为10，trailing stop会随着股价增长，股价若增至20，则跌至15时也会触发STOP】

- trail limit

【市场价15，设置trail为2，stop为13，limit为12.5。当天涨至17，stop涨至15，limit涨至14.5。收盘为16，第二天开盘为13，limit优先于stop，回升至14.5才会成交】

- relative

【ask是10，ofs是9.85】表示想以ask-0.15成交，limit可以不设置

## Margin requirement

- inital margin requirement×股价=inital margin

【假设我要买\$50*100的股票，IMR为30%，则只需要\$1500就能买了，剩下的IBKR会借你，并按margin rate收利息】

【cash account+股票价值（net liq value）>total inital margin（不包括commission fee），就会借你TIM-cash】

## Portfolio

- net liq value
- daliy P&L
- daliy P&L %
- unrealized
- realized
- maint.Margin(maintenance margin)

维持保证金=hold股票最小的equity权益

- SMA(Special Memorandum Account)

## ATR(Averange True Range)

















































