# Inditex: control de inventario con RFID
 
**Grupo:** Luis Vasquez, Sergio Serrano, Èric Cedran

> Radiografía de un caso de uso de Big Data · Práctica del Módulo 1
 
## 1. Problema
 
Inditex es el grupo textil gallego que gestiona Zara, Massimo Dutti, Bershka y otras marcas. Su modelo se basa en series cortas, surtido cambiante y reposición rápida con poco stock [[5]](https://www.modaes.com/empresa/inditex-vende-mas-con-menos-reduce-su-stock-por-segundo-trimestre-consecutivo).
 
Necesita saber **qué prendas hay en cada tienda, por modelo y talla**, para decidir qué enviarle. Hasta 2006, los encargados pedían a mano, a menudo de más porque cobraban según sus ventas, y unas 60 personas recortaban los pedidos [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). El stock también se contaba a mano. Zara introdujo primero un modelo matemático de reparto (2006) [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) y después el RFID, que identifica cada prenda por radiofrecuencia: se implantó desde 2014 [[6]](https://www.cio.com/article/2079746/tyco-en-el-inventario-inteligente-del-inditex.html) y en 2016 ya estaba en todas las tiendas Zara [[3]](https://uk.fashionnetwork.com/news/Zara-deploys-radio-frequency-technology-for-identifying-skus,847892.html).
 
## 2. Datos
 
| Dato | Fuente | Familia |
|---|---|---|
| Lecturas RFID (prenda, lector, hora) | Etiquetas y lectores en centros logísticos y tiendas | Semiestructurado |
| Ventas, stock y pedidos de tienda | TPV y sistemas internos | Estructurado |
| Pedidos online | Web y app | Estructurado / semiestructurado |
 
| V | ¿Pesa mucho? | Por qué |
|---|---|---|
| Volumen | Sí | Más de 1.000 millones de prendas al año, cada una con su identificador [[7]](https://ww.fashionnetwork.com/news/Inditex-controls-the-whereabouts-of-more-than-1-billion-garments,669034.html) |
| Velocidad | Sí | Envíos dos veces por semana, decididos en pocas horas con las ventas del día anterior [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) |
| Variedad | Media | Sobre todo lecturas y ventas, con formatos homogéneos |
| Veracidad | **La clave** | Un reparto óptimo calculado sobre un stock equivocado es un mal reparto |
| Valor | Sí | Más ventas con menos inventario [[4]](https://fortune.com/2019/12/11/zara-sewn-in-tags-inventory/)[[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) |
 
**Estimación de volumen (nuestra):** cada prenda pasa entre 5 y 6 semanas en tienda [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). Con un inventario RFID al día (suposición nuestra), son unas 40 lecturas en tienda más unas 4 de logística, recepción y venta: **unas 45 por prenda**. × 1.000 millones de prendas al año [[7]](https://ww.fashionnetwork.com/news/Inditex-controls-the-whereabouts-of-more-than-1-billion-garments,669034.html) = **45.000 millones de lecturas al año** (unos 120 millones al día). A 100 bytes por lectura, salen unos **4,5 TB al año**, y más si se cuentan las lecturas repetidas de una misma pasada. A eso se suman **millones de decisiones de envío cada semana** [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).
 
## 3. Tecnología
 
| Capa | En este caso | Herramienta |
|---|---|---|
| Fuentes | Chip RFID dentro de la alarma antirrobo, reutilizable [[3]](https://uk.fashionnetwork.com/news/Zara-deploys-radio-frequency-technology-for-identifying-skus,847892.html)[[7]](https://ww.fashionnetwork.com/news/Inditex-controls-the-whereabouts-of-more-than-1-billion-garments,669034.html) | Etiquetas RFID/AM de Tyco [[6]](https://www.cio.com/article/2079746/tyco-en-el-inventario-inteligente-del-inditex.html) |
| Ingesta | Movimientos de cada prenda en tiempo real [[9]](https://www.modaes.com/empresas/las-maquinitas-de-inditex-que-es-y-para-que-sirve-open-platform) y PDA del personal [[7]](https://ww.fashionnetwork.com/news/Inditex-controls-the-whereabouts-of-more-than-1-billion-garments,669034.html) | Lectores RFID de alta capacidad [[9]](https://www.modaes.com/empresas/las-maquinitas-de-inditex-que-es-y-para-que-sirve-open-platform) |
| Almacenamiento | Stock de tiendas y almacenes, y ventas | 2010: AS/400 y SQL Server [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) · 2020: nube híbrida [[9]](https://www.modaes.com/empresas/las-maquinitas-de-inditex-que-es-y-para-que-sirve-open-platform) |
| Procesamiento | Unos 15.000 modelos por semana para repartir 6 millones de unidades [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) | 2010: AMPL y CPLEX [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) · 2020: microservicios [[9]](https://www.modaes.com/empresas/las-maquinitas-de-inditex-que-es-y-para-que-sirve-open-platform) |
| Análisis | Stock óptimo y reparto de las prendas nuevas | Machine learning y motor analítico creado con el MIT [[9]](https://www.modaes.com/empresas/las-maquinitas-de-inditex-que-es-y-para-que-sirve-open-platform) |
 
Desde 2018, Inditex construye su propia plataforma, **Inditex Open Platform**, en lugar de externalizarla [[9]](https://www.modaes.com/empresas/las-maquinitas-de-inditex-que-es-y-para-que-sirve-open-platform).
 
## 4. Análisis
 
- **Descriptivo:** qué hay y dónde, en tiempo real (RFID).
- **Predictivo:** demanda de la semana siguiente por talla y tienda, primero con regresión [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf) y hoy también con machine learning [[9]](https://www.modaes.com/empresas/las-maquinitas-de-inditex-que-es-y-para-que-sirve-open-platform).
- **Prescriptivo:** un modelo de optimización decide cuánto enviar a cada tienda para maximizar las ventas globales [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).
 
El valor se crea en la **decisión**: lectura (dato) → "faltan tallas M" (información) → "sin M, la prenda se retira" (conocimiento) → envío (decisión).
 
## 5. Valor
 
- **Más ventas:** un experimento controlado midió entre un +3 % y un +4 %, unos 233 millones de dólares de ingresos adicionales en 2007 [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).
- **Menos inventario:** en un trimestre crecieron un 7,5 % con un 5 % menos de stock [[5]](https://www.modaes.com/empresa/inditex-vende-mas-con-menos-reduce-su-stock-por-segundo-trimestre-consecutivo). Una tienda de Bilbao funcionaba con un 20 % menos de inventario [[4]](https://fortune.com/2019/12/11/zara-sewn-in-tags-inventory/).
- **Menos pérdidas:** las pérdidas por hurto y errores suponían el 0,8 % de las ventas, unos 170 millones de euros [[7]](https://ww.fashionnetwork.com/news/Inditex-controls-the-whereabouts-of-more-than-1-billion-garments,669034.html).
- **Para el cliente:** encuentra su talla o sabe si hay stock en otra tienda [[2]](https://www.supplychainbrain.com/logistics/all-logistics/article/15861709/retail-apparel-industry-taps-rfid-for-inventory-accuracy).
 
## 6. Riesgos
 
- **Datos personales:** la etiqueta identifica la prenda, no a la persona, y sus datos se borran al desactivar la alarma en caja [[7]](https://ww.fashionnetwork.com/news/Inditex-controls-the-whereabouts-of-more-than-1-billion-garments,669034.html). El riesgo está en **cruzar** las lecturas con la app o las compras online. No hay categorías especiales.
- **RGPD:** minimización, limitación de la finalidad (no usar los datos para perfilar clientes) y transparencia.
- **Sesgos:** el modelo prefiere enviar a las tiendas que pueden completar las tallas antes que repartir poco a todas [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). Las **tiendas pequeñas** o las **tallas minoritarias** pueden salir perdiendo. Además, Zara adapta las tallas de cada tienda a la población de la zona, por ejemplo a su peso medio [[10]](https://www.ie.edu/insights/es/articulos/zara-tecnologia-experiencia-usuario-motores-del-negocio/), así que quien se aleja de esa media puede quedarse sin su talla.
- **Si se equivoca:** stock fantasma o roturas de stock. Como salvaguarda, el equipo puede revisar y modificar cualquier envío [[8]](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf).
 
## Nuestra opinión
 
Es un buen uso del Big Data: datos fiables (RFID) más buenas decisiones (modelos), con personas que supervisan. Además, reduce el desperdicio, porque la alarma se reutiliza más de 100 veces [[7]](https://ww.fashionnetwork.com/news/Inditex-controls-the-whereabouts-of-more-than-1-billion-garments,669034.html). Añadiríamos transparencia sobre el cruce con los datos de la app y vigilaríamos que la reposición automática no penalice a las tiendas pequeñas.
 
## Fuentes
 
1. [Inditex extenderá a 2.000 tiendas este año su tecnología RFID (Modaes, 2016)](https://www.modaes.com/empresas/inditex-extendera-a-2000-tiendas-este-ano-su-tecnologia-rfid-para-perfeccionar-su-operativa)
2. [Retail Apparel Industry Taps RFID for Inventory Accuracy (SupplyChainBrain, 2016)](https://www.supplychainbrain.com/logistics/all-logistics/article/15861709/retail-apparel-industry-taps-rfid-for-inventory-accuracy)
3. [Zara deploys radio frequency technology for identifying SKUs (FashionNetwork, 2017)](https://uk.fashionnetwork.com/news/Zara-deploys-radio-frequency-technology-for-identifying-skus,847892.html)
4. [Zara Owner Adopts Sewn-In Tags and Other Ways to Track and Slash Inventory (Fortune/Bloomberg, 2019)](https://fortune.com/2019/12/11/zara-sewn-in-tags-inventory/)
5. [Inditex vende más con menos: reduce su stock por segundo trimestre consecutivo (Modaes)](https://www.modaes.com/empresa/inditex-vende-mas-con-menos-reduce-su-stock-por-segundo-trimestre-consecutivo)
6. [Tyco en el inventario inteligente de Inditex (CIO España)](https://www.cio.com/article/2079746/tyco-en-el-inventario-inteligente-del-inditex.html)
7. [Inditex controls the whereabouts of more than 1 billion garments (FashionNetwork)](https://ww.fashionnetwork.com/news/Inditex-controls-the-whereabouts-of-more-than-1-billion-garments,669034.html)
8. Caro, F., Gallien, J. et al. (2010). [Zara Uses Operations Research to Reengineer Its Global Distribution Process](https://web.mit.edu/people/jgallien/ZaraInterfaces2010.pdf). *Interfaces*, 40(1), 71-84. DOI: [10.1287/inte.1090.0472](https://doi.org/10.1287/inte.1090.0472)
9. [Las «maquinitas» de Inditex: qué es y para qué sirve Open Platform (Modaes, 2020)](https://www.modaes.com/empresas/las-maquinitas-de-inditex-que-es-y-para-que-sirve-open-platform)
10. [Zara: tecnología y experiencia de usuario como motores del negocio (IE Insights, 2017)](https://www.ie.edu/insights/es/articulos/zara-tecnologia-experiencia-usuario-motores-del-negocio/)
 
