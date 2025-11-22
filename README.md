Install dependencies:

```bash
npm i
```

```bash
cd contracts
npm i
forge build
```

1. Generate web proof and compress

```bash
npm run prove
```

2. Deploy Verifier contract 

```bash
cd contracts
```

```bash
npm run deploy sepolia
```

3. Verify verifier contract

```bash
npm run verify sepolia <your-contract-address>
```

4. Verify proof:

```bash
npm run submit sepolia ../proof.json
```