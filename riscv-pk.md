root@fpga0:~# ./fesvr-zynq pk ~handong/github/riscv-tests/pkxf.rv -n xorSigmoidSymmetric-fixed.16bin -t xorSigmoidSymmetric-fixed.train -e100 -m10
X-FILES/DANA Info:

  Transaction Table Entries: 1

  Elements per Block:        4

  PEs:                       3

  Cache Entries:             2

[INFO] Found binary point 14
size = 34
elements_per_block: 4, num_valid: 1
total_layers = 2
layer_offset = 16
ptr = 32
t.connections_per_epoch = 33

input:
-16384 -16384 
output:
-16384 
input:
-16384 16384 
output:
16384 
input:
16384 -16384 
output:
16384 
input:
16384 16384 
output:
-16384 
[INFO] Done reading input file, 2 1
0.700000 16384.000000 11468
2867 0
[INFO] Computed learning rate is 0xb33
[INFO] 0x36050 <- Table Head
[INFO]   |-> 0x36050: size:                     0x1
[INFO]       0x36058: * entry:                  0x36070
[INFO]         |-> [0] 0x36070: num_configs:    0x1
[INFO]         |       0x36074: num_valid:      0x1
[INFO]         |       0x36078: asid_nnid:      0x36090
[INFO]         |         |-> [0] 0x36090: size:             0x22
[INFO]         |         |       0x36098: elements_per_block: 0d4
[INFO]         |         |       0x360a0: * config:           0x36660
[INFO]         |       0x36080: transaction_io: 0x360b0
[INFO]         |         |-> 0x360b0: header:   0x0
[INFO]         |         |   0x360b8: * input:  0x360d0
[INFO]         |         |   0x360c0: * output: 0x36100
cycles: 1637896
[STAT] epoch 0 id 0 bp 14 mse 1.03157693
[STAT] epoch 10 id 0 bp 14 mse 0.98926378
[STAT] epoch 20 id 0 bp 14 mse 0.96295700
[STAT] epoch 30 id 0 bp 14 mse 0.88830202
[STAT] epoch 40 id 0 bp 14 mse 0.71772405
[STAT] epoch 50 id 0 bp 14 mse 0.37129650
[STAT] epoch 60 id 0 bp 14 mse 0.19943481
[STAT] epoch 70 id 0 bp 14 mse 0.12536569
[STAT] epoch 80 id 0 bp 14 mse 0.07838210
[STAT] epoch 90 id 0 bp 14 mse 0.04855352
