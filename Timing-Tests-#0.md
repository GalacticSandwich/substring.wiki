## Testing Setup

Source Text: kjv.txt

These tests were conducted using the bash "time" utility, and the raw output has been copied into each section of the tables below.

## Test Set I - "@the"

Number of Substrings: 0

|  | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin-Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Run 0 | 0m0.147s, 0m0.146s, 0m0.000s | 0m0.193s, 0m0.177s, 0m0.016s | 0m0.203s, 0m0.203s, 0m0.000s | 0m0.136s, 0m0.124s, 0m0.012s | 0m0.142s, 0m0.128s, 0m0.013s
| Run 1 | 0m0.148s, 0m0.136s, 0m0.012s | 0m0.174s, 0m0.165s, 0m0.009s | 0m0.206s, 0m0.185s, 0m0.020s | 0m0.139s, 0m0.131s, 0m0.008s | 0m0.137s, 0m0.129s, 0m0.008s
| Run 2 | 0m0.146s, 0m0.138s, 0m0.008s | 0m0.173s, 0m0.168s, 0m0.005s | 0m0.216s, 0m0.196s, 0m0.020s | 0m0.158s, 0m0.146s, 0m0.012s | 0m0.147s, 0m0.131s, 0m0.017s
| Run 3 | 0m0.163s, 0m0.143s, 0m0.020s | 0m0.191s, 0m0.181s, 0m0.009s | 0m0.220s, 0m0.203s, 0m0.017s | 0m0.153s, 0m0.132s, 0m0.021s | 0m0.151s, 0m0.134s, 0m0.016s
| Run 4 | 0m0.158s, 0m0.140s, 0m0.017s | 0m0.216s, 0m0.203s, 0m0.013s | 0m0.223s, 0m0.207s, 0m0.017s | 0m0.155s, 0m0.137s, 0m0.018s | 0m0.158s, 0m0.130s, 0m0.028s
| Run 5 | 0m0.163s, 0m0.154s, 0m0.009s | 0m0.191s, 0m0.182s, 0m0.009s | 0m0.174s, 0m0.153s, 0m0.021s | 0m0.150s, 0m0.133s, 0m0.017s | 0m0.148s, 0m0.132s, 0m0.016s

## Test Set II - "Tubalcain"

Number of Substrings: 2

|  | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin-Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Run 0 | 0m0.152s, 0m0.147s, 0m0.005s | 0m0.211s, 0m0.203s, 0m0.008s | 0m0.335s, 0m0.322s, 0m0.013s | 0m0.142s, 0m0.126s, 0m0.016s | 0m0.142s, 0m0.129s, 0m0.013s
| Run 1 | 0m0.159s, 0m0.146s, 0m0.012s | 0m0.228s, 0m0.216s, 0m0.012s | 0m0.349s, 0m0.324s, 0m0.024s | 0m0.157s, 0m0.152s, 0m0.004s | 0m0.154s, 0m0.146s, 0m0.009s
| Run 2 | 0m0.178s, 0m0.165s, 0m0.013s | 0m0.227s, 0m0.208s, 0m0.020s | 0m0.363s, 0m0.351s, 0m0.009s | 0m0.158s, 0m0.142s, 0m0.017s | 0m0.158s, 0m0.129s, 0m0.030s
| Run 3 | 0m0.173s, 0m0.157s, 0m0.017s | 0m0.225s, 0m0.209s, 0m0.016s | 0m0.332s, 0m0.315s, 0m0.017s | 0m0.146s, 0m0.132s, 0m0.014s | 0m0.162s, 0m0.145s, 0m0.017s
| Run 4 | 0m0.178s, 0m0.162s, 0m0.016s | 0m0.241s, 0m0.225s, 0m0.016s | 0m0.366s, 0m0.361s, 0m0.005s | 0m0.158s, 0m0.145s, 0m0.013s | 0m0.152s, 0m0.135s, 0m0.016s
| Run 5 | 0m0.173s, 0m0.160s, 0m0.013s | 0m0.241s, 0m0.238s, 0m0.004s | 0m0.362s, 0m0.353s, 0m0.009s | 0m0.159s, 0m0.137s, 0m0.021s | 0m0.160s, 0m0.151s, 0m0.008s

## Test Set III - "Omega"

Number of Substrings: 4

|  | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin-Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Run 0 | 0m0.146s, 0m0.139s, 0m0.008s | 0m0.185s, 0m0.174s, 0m0.012s | 0m0.227s, 0m0.207s, 0m0.021s | 0m0.143s, 0m0.127s, 0m0.016s | 0m0.134s, 0m0.118s, 0m0.016s
| Run 1 | 0m0.147s, 0m0.139s, 0m0.008s | 0m0.193s, 0m0.173s, 0m0.020s | 0m0.225s, 0m0.213s, 0m0.012s | 0m0.153s, 0m0.137s, 0m0.017s | 0m0.158s, 0m0.144s, 0m0.013s
| Run 2 | 0m0.155s, 0m0.141s, 0m0.014s | 0m0.304s, 0m0.273s, 0m0.024s | 0m0.248s, 0m0.239s, 0m0.008s | 0m0.249s, 0m0.221s, 0m0.028s | 0m0.143s, 0m0.134s, 0m0.009s
| Run 3 | 0m0.160s, 0m0.140s, 0m0.021s | 0m0.178s, 0m0.158s, 0m0.020s | 0m0.369s, 0m0.352s, 0m0.012s | 0m0.333s, 0m0.287s, 0m0.044s | 0m0.139s, 0m0.127s, 0m0.012s
| Run 4 | 0m0.240s, 0m0.226s, 0m0.013s | 0m0.175s, 0m0.151s, 0m0.024s | 0m0.539s, 0m0.497s, 0m0.040s | 0m0.155s, 0m0.143s, 0m0.012s | 0m0.183s, 0m0.170s, 0m0.013s
| Run 5 | 0m0.250s, 0m0.230s, 0m0.017s | 0m0.334s, 0m0.308s, 0m0.020s | 0m0.408s, 0m0.377s, 0m0.025s | 0m0.152s, 0m0.128s, 0m0.024s | 0m0.163s, 0m0.131s, 0m0.033s

## Test Set IV - "Abram"

Number of Substrings: 61

|  | Knuth-Morris-Pratt | Rabin-Karp (Character Hash) | Rabin-Karp (Rabin Fingerprint) | strstr() | memchr() + Brute Force
| --- | --- | --- | --- | --- | ---
| Run 0 | 0m0.179s, 0m0.162s, 0m0.017s | 0m0.248s, 0m0.228s, 0m0.020s | 0m0.275s, 0m0.266s, 0m0.008s | 0m0.141s, 0m0.116s, 0m0.024s | 0m0.159s, 0m0.146s, 0m0.013s
| Run 1 | 0m0.172s, 0m0.152s, 0m0.020s | 0m0.202s, 0m0.194s, 0m0.008s | 0m0.269s, 0m0.264s, 0m0.005s | 0m0.159s, 0m0.131s, 0m0.029s | 0m0.153s, 0m0.143s, 0m0.009s
| Run 2 | 0m0.190s, 0m0.177s, 0m0.012s | 0m0.457s, 0m0.428s, 0m0.024s | 0m0.435s, 0m0.398s, 0m0.025s | 0m0.283s, 0m0.242s, 0m0.031s | 0m0.157s, 0m0.140s, 0m0.017s
| Run 3 | 0m0.240s, 0m0.208s, 0m0.028s | 0m0.528s, 0m0.488s, 0m0.036s | 0m0.263s, 0m0.243s, 0m0.020s | 0m0.215s, 0m0.174s, 0m0.034s | 0m0.293s, 0m0.272s, 0m0.020s
| Run 4 | 0m0.363s, 0m0.340s, 0m0.020s | 0m0.402s, 0m0.363s, 0m0.036s | 0m0.392s, 0m0.367s, 0m0.025s | 0m0.185s, 0m0.173s, 0m0.012s | 0m0.216s, 0m0.201s, 0m0.016s
| Run 5 | 0m0.259s, 0m0.236s, 0m0.020s | 0m0.357s, 0m0.315s, 0m0.034s | 0m0.523s, 0m0.487s, 0m0.033s | 0m0.319s, 0m0.296s, 0m0.017s | 0m0.151s, 0m0.125s, 0m0.025s