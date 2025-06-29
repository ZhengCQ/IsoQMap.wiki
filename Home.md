## Error Note
### XAEM librt.so.1 Problem 
#### Problem
Running TxIndexer gives:
```
/fastshare/.../TxIndexer: /lib64/libc.so.6: version `GLIBC_2.36' not found
/fastshare/.../TxIndexer: /lib64/libc.so.6: version `GLIBC_ABI_DT_RELR' not found
```
#### Cause
The binary loads its own librt.so.1 from:
```text
XAEM-binary-0.1.1-cq/lib/librt.so.1
```
This library was built on a system with glibc ≥ 2.36.
On systems with older glibc, symbols are missing → error occurs.
#### Solution
Recommended fix:
Rename or remove the bundled librt.so.1 so the system library is used instead.
```bash
mv /fastshare/.../XAEM-binary-0.1.1-cq/lib/librt.so.1 \
   /fastshare/.../XAEM-binary-0.1.1-cq/lib/librt.so.1.bk
```
This forces `TxIndexer` to use `/lib64/librt.so.1` from the system, avoiding version issues

### OSEA Problem eqtl
#### Problem
Error: Duplicated SNP IDs found: 22_51238249_A_C_b37 .(Untill now, sex chromsomes is not supported)
#### Solution
Change X chromsome to 23 chromsome in bim file
