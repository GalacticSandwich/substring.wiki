## Testing Setup

Source Data: data/kjv.txt

## Test Set I - "@the"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | 0m2.510s, 0m2.498s, 0m0.012s | 0m6.330s, 0m6.314s, 0m0.016s | 0m9.063s, 0m9.047s, 0m0.012s | 0m0.229s, 0m0.216s, 0m0.013s | 0m0.222s, 0m0.210s, 0m0.012s
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | 0m2.587s, 0m2.570s, 0m0.016s | 0m6.365s, 0m6.352s, 0m0.012s | 0m9.201s, 0m9.164s, 0m0.036s | 0m0.250s, 0m0.233s, 0m0.016s | 0m0.213s, 0m0.201s, 0m0.012s
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set II - "Seth"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | 0m0.143s, 0m0.131s, 0m0.012s | 0m0.168s, 0m0.159s, 0m0.009s | 0m0.183s, 0m0.167s, 0m0.016s | 0m0.136s, 0m0.131s, 0m0.004s | 0m0.136s, 0m0.123s, 0m0.013s
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | 0m2.465s, 0m2.424s, 0m0.040s | 0m6.637s, 0m6.620s, 0m0.016s | 0m10.369s, 0m10.331s, 0m0.036s | 0m0.270s, 0m0.262s, 0m0.008s | 0m0.230s, 0m0.217s, 0m0.013s
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set III - "Tubalcain"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | 0m0.143s, 0m0.138s, 0m0.005s | 0m0.201s, 0m0.193s, 0m0.008s | 0m0.245s, 0m0.225s, 0m0.020s | 0m0.152s, 0m0.144s, 0m0.009s | 0m0.154s, 0m0.145s, 0m0.009s
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | 0m2.738s, 0m2.718s, 0m0.021s | 0m8.684s, 0m8.648s, 0m0.024s | 0m21.836s, 0m21.807s, 0m0.020s | 0m0.257s, 0m0.232s, 0m0.025s | 0m0.266s, 0m0.241s, 0m0.025s
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set IV - "Adam"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | 0m0.137s, 0m0.125s, 0m0.012s | 0m0.158s, 0m0.149s, 0m0.009s | 0m0.165s, 0m0.153s, 0m0.013s | 0m0.151s, 0m0.135s, 0m0.016s | 0m0.167s, 0m0.158s, 0m0.009s
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | 0m2.681s, 0m2.645s, 0m0.037s | 0m7.098s, 0m7.038s, 0m0.057s | 0m12.794s, 0m12.739s, 0m0.049s | 0m0.321s, 0m0.278s, 0m0.029s | 0m0.438s, 0m0.386s, 0m0.048s
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set V - "Abram"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | 0m0.148s, 0m0.127s, 0m0.022s | 0m0.210s, 0m0.198s, 0m0.013s | 0m0.292s, 0m0.276s, 0m0.017s | 0m0.137s, 0m0.129s, 0m0.008s | 0m0.137s, 0m0.126s, 0m0.012s
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | 0m2.530s, 0m2.490s, 0m0.040s | 0m7.440s, 0m7.406s, 0m0.033s | 0m12.831s, 0m12.793s, 0m0.037s | 0m0.418s, 0m0.302s, 0m0.056s | 0m0.481s, 0m0.360s, 0m0.057s
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set VI - "Selah"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | 0m0.855s, 0m0.837s, 0m0.017s | 0m2.322s, 0m2.314s, 0m0.008s | 0m4.061s, 0m4.034s, 0m0.024s | 0m0.153s, 0m0.129s, 0m0.025s | 0m0.173s, 0m0.165s, 0m0.008s
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | 0m2.624s, 0m2.531s, 0m0.092s | 0m8.008s, 0m7.906s, 0m0.101s | 0m16.270s, 0m16.165s, 0m0.076s | 0m0.470s, 0m0.339s, 0m0.049s | 0m0.475s, 0m0.328s, 0m0.076s
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set VII - "Ebenezer"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | 0m0.686s, 0m0.670s, 0m0.017s | 0m2.769s, 0m2.753s, 0m0.013s | 0m6.004s, 0m5.980s, 0m0.020s | 0m0.188s, 0m0.172s, 0m0.016s | 0m0.174s, 0m0.169s, 0m0.004s
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | 0m2.482s, 0m2.458s, 0m0.025s | 0m8.499s, 0m8.468s, 0m0.028s | 0m20.572s, 0m20.548s, 0m0.020s | 0m0.277s, 0m0.257s, 0m0.021s | 0m0.222s, 0m0.205s, 0m0.017s
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set VIII - "Mephibosheth"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | 0m0.794s, 0m0.778s, 0m0.017s | 0m3.782s, 0m3.771s, 0m0.008s | 0m10.066s, 0m10.053s, 0m0.012s | 0m0.186s, 0m0.166s, 0m0.021s | 0m0.158s, 0m0.141s, 0m0.017s
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | 0m2.502s, 0m2.477s, 0m0.025s | 0m11.117s, 0m11.073s, 0m0.041s | 0m32.881s, 0m32.859s, 0m0.021s | 0m0.282s, 0m0.269s, 0m0.013s | 0m0.244s, 0m0.208s, 0m0.036s
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set IX - "Omega"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | TBA | TBA | TBA | TBA | TBA
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | TBA | TBA | TBA | TBA | TBA
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set X - "Herod"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | TBA | TBA | TBA | TBA | TBA
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | TBA | TBA | TBA | TBA | TBA
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set XI - "Gabriel"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | TBA | TBA | TBA | TBA | TBA
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | TBA | TBA | TBA | TBA | TBA
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA

## Test Set XII - "Amen"

| | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Search x100 Runs Time | TBA | TBA | TBA | TBA | TBA
| Search Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
| Searchall x100 Runs Time | TBA | TBA | TBA | TBA | TBA
| Searchall Avg. Time/Run | TBA | TBA | TBA | TBA | TBA
