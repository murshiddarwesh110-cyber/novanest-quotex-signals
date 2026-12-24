# NovaNest Signal Engine V2

## Deploy
1. Upload this project to a GitHub repository preserving `server.js`, `package.json`, and `public/index.html`.
2. On Render create a **Web Service** connected to that repository.
3. Runtime Node; Build command `npm install`; Start command `npm start`.
4. Add private environment variables in Render:
   - `TWELVEDATA_API_KEY`
   - `OTCFEED_API_KEY`
5. Deploy and open the Render service URL. `/api/health` shows whether keys are configured.

## Providers and licensing
- Twelve Data: https://twelvedata.com/docs and https://twelvedata.com/pricing
- OTCFeed: https://otcfeed.com/docs
- OTCFeed is independent, not Quotex. Its documentation says free keys are delayed 15 minutes; live data requires a paid plan.
- Twelve Data free Basic is for internal testing; public display may require an appropriate business licence. Confirm current terms before public use.
- Never commit API keys or expose them in frontend code.

## Rule
BUY: EMA9 > EMA21 and RSI 50–65.
SELL: EMA9 < EMA21 and RSI 35–50.
Otherwise WAIT. Uses completed candles only. This is an illustrative rule, not a proven strategy.
