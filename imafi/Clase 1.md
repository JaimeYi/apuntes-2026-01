## Sistema contable
Los sistemas contables se separan en ...
### Libro diario
- Si una compra tiene factura **tiene I.C.F (IVA Crédito Fiscal)**, si tiene boleta **no tiene I.C.F**.
- Si una venta tiene factura **tiene I.D.F (IVA Débito Fiscal)**, si tiene boleta **tiene I.D.F**.

Un libro diario... y sigue el siguiente formato:
- Fecha
- Detalle
- Debe
- Haber
#### Compra
**Ejemplo:**
Compra:
- Valor neto: $100
- I.C.F (iva credito fiscal): $19
- Valor bruto: $119
Asiento número 1 = Se abre deuda

| Fecha | N° de asiento | Tipo   | Detalle debe | Detalle haber | Debe | Haber |
| ----- | ------------- | ------ | ------------ | ------------- | ---- | ----- |
| 25/10 | 1             | Activo | Mercaderia   |               | $100 |       |
|       |               | Activo | I.C.F        |               | $19  |       |
|       |               | Pasivo |              | Proveedor     |      | $119  |
Glosa: C/SF 1707
Asiento número 2 = Se cierra deuda

| Fecha | N° de asiento | Tipo   | Detalle debe | Detalle haber | Debe | Haber |
| ----- | ------------- | ------ | ------------ | ------------- | ---- | ----- |
|       | 2             | Pasivo | Proveedor    |               | $119 |       |
|       |               | Activo |              | Banco         |      | $119  |
Glosa: C/SF 1707
**Activo** = Todo lo que la empresa tiene
#### Venta

| Fecha | N° de asiento | Tipo     | Detalle debe | Detalle haber | Debe | Haber |
| ----- | ------------- | -------- | ------------ | ------------- | ---- | ----- |
| xx/xx | 1             | Activo   | Cliente      |               | $119 |       |
|       |               | Pasivo   |              | I.D.F         |      | $19   |
|       |               | Ganancia |              | Ventas        |      | $100  |
Glosa: VTA S/F 7

| Fecha | N° de asiento | Tipo    | Detalle debe   | Detalle haber | Debe | Haber |
| ----- | ------------- | ------- | -------------- | ------------- | ---- | ----- |
|       | 2             | Pérdida | Costo de venta |               | $50  |       |
|       |               | Activo  |                | Mercaderia    |      | $50   |
Glosa: Costo de VTA

| Fecha | N° de asiento | Tipo   | Detalle debe | Detalle haber | Debe | Haber |
| ----- | ------------- | ------ | ------------ | ------------- | ---- | ----- |
|       | 3             | Activo | Banco        |               | $119 |       |
|       |               | Activo |              | Cliente       |      | $119  |
Glosa: Nos cancela F/7

Formulario 29 = Mensual
Formulario 22 =  Anual
### Libro mayor (cuenta T)
- Total Débitos > Total Créditos => Saldo deudor
- Total Débitos < Total Créditos => Saldo acreedor
- Total Débitos = Total Créditos => Cuenta saldada o balanceada
![[Pasted image 20260304193330.png]]

Siguiendo el ejemplo anterior

| Debe | Proveedor | Haber |
| ---- | --------- | ----- |
| $119 |           | $119  |
Débito                         Crédito
$119                             $119
**Saldada / balanceada**

| Debe | Mercaderia | Haber |
| ---- | ---------- | ----- |
| $100 |            | $50   |
Débito                          Crédito
$100                             $50
**Saldo deudor**

| Debe | Ventas | Haber |
| ---- | ------ | ----- |
| $0   |        | $100  |
Débito                          Crédito
$0                                 $100
Saldo = $100
**Saldo acreedor**