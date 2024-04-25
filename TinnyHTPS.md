# Samenvatting

## Basis

tinyhttps is een web framework voor Node.js
Ik heb geprobeerd in mijzelf in te lezen over Application (class), Middleware (Object) en Handler(funtion) maar ik begrijp er niet heel veel van. 
```ejs
app.use((req, res) => {
  res.send({ query: req.query })
})
```
`.use((req, res)` - is de handler (function)
app - is de middleware (object)

Async Handlers supporten asychronische functies heb geen wat dit in houd.

### Next

Gebruik next() in je middleware chain om naar de volgende handler te switchen

app
  .use((_, res) => res.end('Hello World'))
  .use((_, res) => res.end('I am the unreachable middleware'))

## Middleware

### sirv 
Is voor serving static files.


