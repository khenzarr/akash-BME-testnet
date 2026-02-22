<img width="1170" height="156" alt="image" src="https://github.com/user-attachments/assets/f98af361-5dac-49db-ba55-be73bd3ac83e" />


🚀 Akash BME Testnet Katılım Rehberi
Testnet için form doldurmanız gerekiyor. Tüm işlemlerin submission formlarında çıktısı isteniyor.
Form Link: [Form Link](docs.google.com/forms/d/e/1FAIpQLSfeDjDyv1DFvLuee5wRJDmeLHIdG7qlcwyhS1_WH-sfTSQqcw/viewform?usp=send_form)

X: [cryptokhenzar](https://x.com/cryptokhenzar)

X: [WhaleWeb3](https://x.com/WhaleWeb3)

📋 İçindekiler
Ön Hazırlıklar

* Container Oluşturma ve Kurulum

* Category 0: Pre-Flight Health Checks

* Category 1: Deployment Creation

* Category 2: Deployment Closure & Refunds

* Category 3: Provider Settlement

* Category 4: Epoch-Based Processing

* Category 5: Direct Message Operations

* Category 6: Circuit Breaker (1. adımdan sonrası 24 Şubat 2026'da yapılacak. Discord duyuru takip edelim)

* Category 7: Dynamic Epoch Timing

* Category 8: Event Emissions

* Category 9: Edge Cases

* Category 10: End-to-End Scenarios

Bug Raporlama

## Ön Hazırlıklar
Docker Desktop Kurulumu
- Windows için Docker Desktop'ı indir ve kur
https://www.docker.com/products/docker-desktop/

- PowerShell'i Yönetici Olarak Çalıştır
- Windows'ta PowerShell'i yönetici olarak aç
- Başlat menüsü -> PowerShell -> Sağ tık -> Yönetici olarak çalıştır

## Container Oluşturma ve Kurulum
1. Yeni Container Oluştur
```bash
docker run -it --name akash-testnet ghcr.io/akash-network/node:latest /bin/bash
```

2. Environment Variable'ları Ayarla
```bash
export AKASH_NODE="https://testnetrpc.akashnet.net:443"
export AKASH_CHAIN_ID="testnet-8"
export AKASH_KEYRING_BACKEND="test"
export AKASH_GAS="auto"
export AKASH_GAS_ADJUSTMENT="1.5"
export AKASH_GAS_PRICES="0.025uakt"
```

3. Temel Araçları Kur
```bash
apt-get update && apt-get install -y wget unzip jq
```

4. Testnet Binary İndir
```bash
cd /tmp
wget https://github.com/akash-network/node/releases/download/v2.1.0-a17/akash_linux_amd64.zip
unzip akash_linux_amd64.zip
chmod +x akash
mv akash /usr/local/bin/akash-testnet
```

0.5: Collateral ratio check
```bash
akash query bme status --node $AKASH_NODE | grep collateral_ratio
# collateral_ratio > 0.95 olmalı
```

0.6: Mint status check
```bash
akash query bme status --node $AKASH_NODE
# status: mint_status_healthy olmalı
```

0.7: Token supply baseline
```bash
akash query bank total --denom uakt --node $AKASH_NODE
akash query bank total --denom uact --node $AKASH_NODE
```

0.8: Vault state baseline (pending ops check)
```bash
akash query bme vault-state --node $AKASH_NODE
sleep 60
akash query bme vault-state --node $AKASH_NODE
# balances.uakt > remint_credits ise pending ops var
```

0.9: Test wallet setup
```bash
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
```

0.10: Provider availability
```bash
akash query provider list --node $AKASH_NODE
# En az 1 provider listelenmeli
```

## Category 1: Deployment Creation
Ön Hazırlık: deploy.yml dosyası oluştur
```bash
cat > deploy.yml << 'EOF'
---
version: "2.0"
services:
  web:
    image: nginx:latest
    expose:
      - port: 80
        to:
          - global: true
profiles:
  compute:
    web:
      resources:
        cpu:
          units: 0.1
        memory:
          size: 128Mi
        storage:
          size: 1Gi
  placement:
    akash:
      pricing:
        web:
          denom: uact
          amount: 10000
deployment:
  web:
    akash:
      profile: web
      count: 1
EOF
```

1.1: Create standard deployment
```bash
# 100 AKT mint et
akash tx bme mint-act 100akt --from wallet1 --keyring-backend test -y

# 60 saniye bekle (epoch)
sleep 60

# ACT bakiyesini kontrol et
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE

# Sertifika oluştur
akash tx cert generate client --from wallet1 --keyring-backend test -y
akash tx cert publish client --from wallet1 --keyring-backend test --gas auto --gas-prices 0.025uakt -y

# Deployment oluştur
akash tx deployment create deploy.yml --from wallet1 --deposit 2000000uact --keyring-backend test -y
# DSEQ'yi kaydet

# 30 saniye bekle
sleep 30

# Teklifleri kontrol et
akash query market bid list --owner $(akash keys show wallet1 -a) --dseq <DSEQ> --node $AKASH_NODE

# Lease oluştur
export PROVIDER="akash1wr4663g2kydjw4vmwtqsy8f4fevnvntuuhyusn"
akash tx market lease create --dseq <DSEQ> --provider $PROVIDER --from wallet1 --keyring-backend test --gas auto --gas-prices 0.025uakt -y

# Manifest gönder
provider-services send-manifest deploy.yml --dseq <DSEQ> --provider $PROVIDER --from wallet1 --keyring-backend test --node $AKASH_NODE

# Lease status kontrol et
provider-services lease-status --dseq <DSEQ> --provider $PROVIDER --from wallet1 --keyring-backend test --node $AKASH_NODE
# URI'yi kaydet
```

1.2: Create deployment - insufficient funds
```bash
# Mevcut ACT bakiyesinden yüksek deposit ile dene
akash tx deployment create deploy.yml --from wallet1 --deposit 50000000uact --keyring-backend test -y
# "insufficient balance" hatası alınmalı
```

1.3: Create deployment - minimum deposit
```bash
# Minimum deposit (1M uact) ile dene
akash tx deployment create deploy.yml --from wallet1 --deposit 1000000uact --keyring-backend test -y

# 30 saniye bekle
sleep 30

# Lease oluştur
akash tx market lease create --dseq <DSEQ> --provider $PROVIDER --from wallet1 --keyring-backend test --gas auto --gas-prices 0.025uakt -y

# Manifest gönder
provider-services send-manifest deploy.yml --dseq <DSEQ> --provider $PROVIDER --from wallet1 --keyring-backend test --node $AKASH_NODE
```

1.4: Multiple deployments from single wallet
```bash
# 3 deployment arka arkaya oluştur
akash tx deployment create deploy.yml --from wallet1 --deposit 1000000uact --keyring-backend test -y
sleep 2
akash tx deployment create deploy.yml --from wallet1 --deposit 1000000uact --keyring-backend test -y
sleep 2
akash tx deployment create deploy.yml --from wallet1 --deposit 1000000uact --keyring-backend test -y

# 45 saniye bekle
sleep 45

# Her deployment için lease oluştur ve manifest gönder
for dseq in <DSEQ_A> <DSEQ_B> <DSEQ_C>; do
  akash tx market lease create --dseq $dseq --provider $PROVIDER --from wallet1 --keyring-backend test --gas auto --gas-prices 0.025uakt -y
  provider-services send-manifest deploy.yml --dseq $dseq --provider $PROVIDER --from wallet1 --keyring-backend test --node $AKASH_NODE
done
```

## Category 2: Deployment Closure & Refunds
2.1: Close deployment - ACT escrow returned
```bash
# Deployment seç (Test 1.1'deki deployment)
export DSEQ_CLOSE="<DSEQ>"

# Pre-close ACT balance
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE

# Deployment'ı kapat
akash tx deployment close --dseq $DSEQ_CLOSE --from wallet1 --keyring-backend test --gas auto --gas-prices 0.025uakt -y

# Post-close ACT balance
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
# ACT artmalı (deposit - compute cost)
```

2.2: Burn ACT - Basic Operation
```bash
# Pre-burn balance
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE

# 5 ACT burn et
akash tx bme burn-act 5000000uact --from wallet1 --keyring-backend test --gas auto --gas-prices 0.025uakt -y

# 90 saniye bekle
sleep 90

# Post-burn balance
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
# AKT artmalı
```

2.3: Burn ACT with Price Movement
```bash
# Yeni cüzdan oluştur
akash keys add wallet2 --keyring-backend test

# Faucet'ten fon al
echo "Faucet'te kullanılacak adres: $(akash keys show wallet2 -a)"

# P1 kaydet
akash query oracle prices --node $AKASH_NODE | head -5

# 100 AKT mint et
akash tx bme mint-act 100akt --from wallet2 --keyring-backend test -y
sleep 60

# ACT miktarını kaydet
akash query bank balances $(akash keys show wallet2 -a) --node $AKASH_NODE

# 5 dakika bekle (fiyat değişimi için)
sleep 300

# P2 kaydet
akash query oracle prices --node $AKASH_NODE | head -5

# Tüm ACT'leri burn et
ACT_BALANCE=$(akash query bank balances $(akash keys show wallet2 -a) --node $AKASH_NODE -o json | jq -r '.balances[] | select(.denom=="uact") | .amount')
akash tx bme burn-act ${ACT_BALANCE}uact --from wallet2 --keyring-backend test --gas auto --gas-prices 0.025uakt -y
sleep 90

# Final balance
akash query bank balances $(akash keys show wallet2 -a) --node $AKASH_NODE
# ACT_burned / P2 = alınan AKT
```

## Category 3: Provider Settlement
3.1: Provider receives ACT from settlement
```bash
# Provider adresini tanımla
export PROVIDER="akash1wr4663g2kydjw4vmwtqsy8f4fevnvntuuhyusn"

# Provider başlangıç ACT bakiyesi
akash query bank balances $PROVIDER --node $AKASH_NODE

# Yeni deployment oluştur (Test 1.4'teki deployment'lardan biri)
export DSEQ3="<DSEQ>"

# 2 dakika bekle (settlement için)
sleep 120

# Provider sonrası ACT bakiyesi
akash query bank balances $PROVIDER --node $AKASH_NODE

# Deployment'ı kapat
akash tx deployment close --dseq $DSEQ3 --from wallet1 --keyring-backend test --gas auto --gas-prices 0.025uakt -y

# Provider final bakiyesi
akash query bank balances $PROVIDER --node $AKASH_NODE
```

3.2: Verify lease price matches SDL pricing
```bash
# SDL pricing: amount:10000 uact
# Lease detaylarını sorgula
akash query market lease list --owner $(akash keys show wallet1 -a) --node $AKASH_NODE | grep -E "dseq|price"
# price: 0.622225 uact (≤ 10000)
```

3.3: Verify provider payment on deployment close
```bash
# Kapalı deployment için lease detayları
# created_at ve closed_at bloklarını bul
# rate: 0.622225 uact/block
# withdrawn: X uact

# Hesaplama: blocks_run × rate ≈ withdrawn
```

## Category 4: Epoch-Based Processing
4.1: Verify request queuing
```bash
# Başlangıç vault-state
akash query bme vault-state --node $AKASH_NODE

# 10 AKT mint et
akash tx bme mint-act 10akt --from wallet1 --keyring-backend test -y

# Hemen vault-state sorgula
akash query bme vault-state --node $AKASH_NODE
# balances.uakt artmalı, remint_credits aynı kalmalı

# 60 saniye bekle
sleep 60

# Epoch sonrası vault-state ve balance
akash query bme vault-state --node $AKASH_NODE
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
# remint_credits artmalı, user_balance'da ACT görünmeli
```

4.2: Multiple queued requests
```bash
# Başlangıç balance
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE

# 3 mint işlemi arka arkaya
akash tx bme mint-act 5akt --from wallet1 -y
sleep 2
akash tx bme mint-act 5akt --from wallet1 -y
sleep 2
akash tx bme mint-act 5akt --from wallet1 -y

# 60 saniye bekle
sleep 60

# Son balance
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
# Tüm işlemler işlenmiş olmalı
```

## Category 5: Direct Message Operations
5.1: MsgMintACT - direct AKT to ACT
```bash
# 50 AKT mint et
akash tx bme mint-act 50000000uakt --from wallet1 --keyring-backend test -y
sleep 60
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
```

5.2: MsgBurnACT - direct ACT to AKT
```bash
# 20 ACT burn et
akash tx bme burn-act 20000000uact --from wallet1 --keyring-backend test -y
sleep 60
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
```

5.3: MsgBurnMint - generic AKT to ACT
```bash
# 10 AKT'yi ACT'ye çevir
akash tx bme burn-mint 10000000uakt uact --from wallet1 --keyring-backend test -y
sleep 60
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
```

5.4: MsgBurnMint - generic ACT to AKT
```bash
# 15 ACT'yi AKT'ye çevir
akash tx bme burn-mint 15000000uact uakt --from wallet1 --keyring-backend test -y
sleep 60
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
```

5.5: Pre-fund ACT then deploy later
```bash
# Önce mint (zaten yapıldı)
# Deployment oluştur
akash tx deployment create deploy.yml --from wallet1 --deposit 2000000uact --keyring-backend test -y
```

5.6: Partial ACT withdrawal while deployment runs
```bash
# Aktif deployment ile (örnek: 191183)
akash tx bme burn-act 5000000uact --from wallet1 --keyring-backend test -y
# Deployment hala aktif mi kontrol et
akash query market lease list --owner $(akash keys show wallet1 -a) --node $AKASH_NODE
```

5.7: Input validation - invalid owner address
```bash
akash tx bme mint-act 10000000uakt --from invalid_address --keyring-backend test -y
# "key not found" hatası
```

5.8: Input validation - invalid coins
```bash
akash tx bme mint-act 0uakt --from wallet1 -y
# "amount must not be 0" hatası
```

5.9: Input validation - invalid swap route
```bash
akash tx bme burn-mint 10000000uakt uxxx --from wallet1 -y
# "invalid swap route" hatası
```

5.10: LedgerRecordID verification
```bash
# Başlangıç vault-state
akash query bme vault-state --node $AKASH_NODE

# 10 AKT mint et
akash tx bme mint-act 10000000uakt --from wallet1 -y
sleep 60

# Vault-state tekrar kontrol et
akash query bme vault-state --node $AKASH_NODE
# total_minted ve remint_credits artmalı
```

5.11: Consecutive direct operations
```bash
# Mint 5 AKT
akash tx bme mint-act 5000000uakt --from wallet1 -y
sleep 60

# Mint 3 AKT
akash tx bme mint-act 3000000uakt --from wallet1 -y
sleep 60

# Burn 4 ACT
akash tx bme burn-act 4000000uact --from wallet1 -y
sleep 60

# Final balance
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
```

## Category 6: Circuit Breaker
⚠️ Not: Bu testler 24 Şubat 2026'da Core Team tarafından tetiklenecek.

6.1: Observe MintStatusHealthy (Şimdi yapabilirsiniz)
```bash
akash query bme status --node $AKASH_NODE
akash tx bme mint-act 1000000uakt --from wallet1 -y
```

6.2: Observe MintStatusWarning
```bash
# Core Team trigger sonrası
akash query bme status --node $AKASH_NODE
akash tx bme mint-act 1000000uakt --from wallet1 -y
```

6.3: MintStatusHaltCR
```bash
# Core Team trigger sonrası
akash query bme status --node $AKASH_NODE
akash tx bme mint-act 1000000uakt --from wallet1 -y  # BAŞARISIZ
akash tx bme burn-act 1000000uact --from wallet1 -y   # BAŞARILI
```

6.4: MintStatusHaltOracle
```bash
# Core Team trigger sonrası
akash query bme status --node $AKASH_NODE
akash tx bme mint-act 1000000uakt --from wallet1 -y  # BAŞARISIZ
akash tx bme burn-act 1000000uact --from wallet1 -y   # BAŞARISIZ
```

6.5: Existing deployments continue during halt
```bash
# Halt öncesi aktif deployment'ları kontrol et
akash query market lease list --owner $(akash keys show wallet1 -a) --node $AKASH_NODE
# Halt sırasında tekrar kontrol et
akash query market lease list --owner $(akash keys show wallet1 -a) --node $AKASH_NODE
# Aktif kalmalılar
```

6.6: Circuit breaker recovery
```bash
# Core Team recovery sonrası
akash query bme status --node $AKASH_NODE
akash tx bme mint-act 1000000uakt --from wallet1 -y  # BAŞARILI
```

6.7: Mint status state transitions
```bash
# Tüm geçişleri gözlemle
# Healthy → Warning → HaltCR → Warning → Healthy
# HaltOracle → Previous
```

## Category 7: Dynamic Epoch Timing
7.1: Normal epoch timing
```bash
akash query bme params --node $AKASH_NODE
START=$(date +%s)
akash tx bme mint-act 1000000uakt --from wallet1 -y
sleep 60
END=$(date +%s)
ELAPSED=$((END-START))
echo "Epoch süresi: $ELAPSED saniye"
# ~60-80 saniye arası olmalı
```

7.2: Epoch backoff during Warning
```bash
# Warning state'de (24 Şubat 2026)
START=$(date +%s)
akash tx bme mint-act 1000000uakt --from wallet1 -y
sleep 120
END=$(date +%s)
ELAPSED=$((END-START))
echo "Warning state epoch süresi: $ELAPSED saniye"
# Normalden uzun olmalı (>100s)
```

7.3: Epoch timing recovery
```bash
# Recovery sonrası (24 Şubat 2026)
START=$(date +%s)
akash tx bme mint-act 1000000uakt --from wallet1 -y
sleep 60
END=$(date +%s)
ELAPSED=$((END-START))
echo "Recovery sonrası epoch süresi: $ELAPSED saniye"
# Normale dönmeli (~60-80s)
```

## Category 8: Event Emissions
8.1: Event emission - MintACT
```bash
akash query tx <mint-tx-hash> --output json 2>/dev/null | jq '.events[] | select(.type=="message")' | grep -E "action|module"
# action="/akash.bme.v1.MsgMintACT", module="bme"
```

8.2: Event emission - BurnACT
```bash
akash query tx <burn-tx-hash> --output json 2>/dev/null | jq '.events[] | select(.type=="message")' | grep -E "action|module"
# action="/akash.bme.v1.MsgBurnACT", module="bme"
```

8.3: Event emission - Deployment Close
```bash
akash query tx <close-tx-hash> --output json 2>/dev/null | jq '.events[] | select(.type | contains("EventDeploymentClosed") or contains("EventGroupClosed"))'
# EventDeploymentClosed ve EventGroupClosed görünmeli
```

## Category 9: Edge Cases
9.1: Zero amount operations
```bash
akash tx bme mint-act 0uakt --from wallet1 -y
akash tx bme burn-act 0uact --from wallet1 -y
# "amount must not be 0" hatası
```

9.2: Dust amount operations
```bash
akash tx bme mint-act 1uakt --from wallet1 -y
sleep 60
akash tx bme burn-act 1uact --from wallet1 -y
# Mikro miktarlar işlenmeli
```

9.3: Maximum amount operations
```bash
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
akash tx bme mint-act 500000000uakt --from wallet1 -y
# "insufficient funds" hatası (500M > bakiye)
```

9.4: Rapid sequential operations
```bash
akash tx bme mint-act 1000000uakt --from wallet1 -y
sleep 2
akash tx bme mint-act 1000000uakt --from wallet1 -y
sleep 2
akash tx bme mint-act 1000000uakt --from wallet1 -y
# Tüm işlemler başarılı olmalı, sequence numaraları artmalı
```

9.5: SDL with uakt pricing
```bash
cat > deploy-uakt.yml << 'EOF'
---
version: "2.0"
services:
  web:
    image: nginx:latest
    expose:
      - port: 80
        to:
          - global: true
profiles:
  compute:
    web:
      resources:
        cpu:
          units: 0.1
        memory:
          size: 128Mi
        storage:
          size: 1Gi
  placement:
    akash:
      pricing:
        web:
          denom: uakt
          amount: 1000
deployment:
  web:
    akash:
      profile: web
      count: 1
EOF

akash tx deployment create deploy-uakt.yml --from wallet1 --deposit 2000000uact -y
# "Mismatched denominations (uact != uakt)" hatası
```

## Category 10: End-to-End Scenarios
10.1: Full deployment lifecycle
```bash
# Önceki kategorilerden derlenen işlemler
# mint: <mint-tx-hash>
# deploy: <deploy-tx-hash> (dseq: <dseq>)
# close: <close-tx-hash>
# burn: <burn-tx-hash>

echo "Full lifecycle tamamlandı ✓"
```

10.2: Multi-user concurrent activity
```bash
# 2-3 farklı cüzdan oluştur
akash keys add wallet2 --keyring-backend test
akash keys add wallet3 --keyring-backend test

# Her cüzdana faucet'ten fon al

# Her cüzdan 10 AKT mint etsin
akash tx bme mint-act 10akt --from wallet1 -y
sleep 2
akash tx bme mint-act 10akt --from wallet2 -y
sleep 2
akash tx bme mint-act 10akt --from wallet3 -y

# 60 saniye bekle
sleep 60

# Tüm hesapların ACT bakiyelerini kontrol et
akash query bank balances $(akash keys show wallet1 -a) --node $AKASH_NODE
akash query bank balances $(akash keys show wallet2 -a) --node $AKASH_NODE
akash query bank balances $(akash keys show wallet3 -a) --node $AKASH_NODE
```

##  Bug Raporlama
Karşılaşılan hataları şu formatta raporla:
```bash
### Bug #[NUMARA]: [HATA BAŞLIĞI] (Sev[0-2])

**Açıklama:**
[Hatanın detaylı açıklaması]

**Hata Logları:```
[İlgili hata mesajları]
```

Etki:

[Hatanın etkilediği işlemler]

[Varsa çözüm önerisi]

Severity: Sev[X] - [Açıklama]

---

## Örnek Özet Submission Formatı

Her test için tek satır cevap formatı:
```bash

test: tx=hash..., dseq=123, ACT +/-X, AKT +/-Y, uri=xyz.ingress..., hata="..."

```




