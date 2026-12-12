# Análisis técnico y trading algorítmico

> Del gráfico de velas al sistema que opera solo: análisis técnico con sus fórmulas, *backtesting* y sus sesgos, la arquitectura de un sistema algorítmico, datos de *ticks*, motores de *backtesting*, latencia y colocación, algoritmos de ejecución (VWAP, TWAP), costos de transacción, tamaño de posición, y robots en MQL y Python con los controles que evitan un desastre. No es una recomendación de inversión.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/trading/

---

# Tabla de contenido

*Los 19 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/trading/temario.html.

## Parte 1 · El mercado visto por un trader

Qué es hacer *trading*, qué dicen los datos de quienes lo hacen y cómo se registra un precio.

### 01. Qué es hacer *trading* y por qué la mayoría pierde

*Trading* frente a inversión, los estilos según el horizonte, el peso de la tecnología en cada uno y la evidencia de que ganarle al mercado es difícil.

- Invertir y operar: horizonte, frecuencia y de dónde sale la ganancia
- Estilos: intradía, *swing*, posicional y alta frecuencia, y la tecnología que exige cada uno
- Discrecional, sistemático y algorítmico: decidir con criterio, con reglas escritas o con un programa
- La hipótesis de mercados eficientes en sus tres formas, y sus anomalías documentadas
- Un juego de suma cero antes de costos y negativo después: comisiones, *spread* y deslizamiento
- Lo que muestran los estudios sobre operadores minoristas
- La estrategia que recorre el curso y el aviso: esto no es una recomendación de inversión

**Laboratorios**

- Suma cero: simula mil operadores que lanzan una moneda, agrega costos y mira cuántos terminan ganando y por qué algunos parecen genios
- Costos: mueve la comisión, el *spread* y la frecuencia de operación y mira cómo se come la ventaja de una estrategia

**La idea clave:** Antes de buscar una ventaja, hay que saber cuánto cuesta tenerla.

### 02. Precios, velas, volumen y microestructura

Cómo se registra un precio, cómo se dibuja y qué dice el libro de órdenes sobre lo que costará operar.

- Del *tick* a la barra: apertura, máximo, mínimo y cierre (OHLC) y la temporalidad
- Gráficos de línea, de barras y de velas japonesas
- El volumen y el interés abierto
- *Bid*, *ask*, *spread*, profundidad y deslizamiento (el libro de órdenes y el calce están en Sociedades de corretaje)
- Barras por tiempo, por volumen y por monto: muestrear según la actividad
- Ajustes por dividendos y *splits*, huecos (*gaps*), sesiones y futuros continuos

**Laboratorios**

- De *ticks* a velas: cambia la temporalidad y el tipo de barra (tiempo, volumen, monto) y mira cómo el mismo día se ve como tendencia o como ruido
- Precio ajustado: activa y desactiva el ajuste por dividendos y *splits* y mira la caída falsa en la serie sin ajustar

**Prácticas**

- Descarga en una hoja de cálculo o en Python los precios diarios históricos públicos de un índice y grafica sus velas. Qué observar: dónde hay huecos entre el cierre y la apertura siguiente, y en qué fechas

**La idea clave:** Los datos se revisan antes que la estrategia: un error en la serie se vuelve una ganancia falsa.

## Parte 2 · Análisis técnico

Las herramientas clásicas del análisis técnico escritas como fórmulas y reglas, y la pregunta incómoda de si funcionan.

### 03. Tendencia, patrones e indicadores técnicos como fórmulas

La lectura visual del precio convertida en reglas que una máquina detecta, y las fórmulas de los indicadores más usados.

- Tendencias, soportes y resistencias según Dow, y el problema de la subjetividad
- Patrones gráficos y de velas escritos como reglas: pivotes, triángulos y envolventes
- Medias móviles simple, exponencial y ponderada, y su retraso
- MACD, RSI y estocástico: diferencias de medias y osciladores
- Volatilidad: rango verdadero promedio (ATR) y bandas de Bollinger
- Volumen y fuerza de tendencia: OBV, VWAP como indicador y ADX
- Calcular indicadores de forma vectorizada e incremental, y la redundancia entre ellos

**Laboratorios**

- Detector de pivotes: mueve la ventana de búsqueda y mira qué máximos y mínimos marca la regla, en el índice y en una caminata aleatoria
- Laboratorio de indicadores: mueve el periodo de las medias, del RSI y de las bandas sobre el índice del curso y mira cómo cambian las señales
- Retraso frente a ruido: compara una media simple y una exponencial del mismo periodo ante un cambio brusco de precio

**La idea clave:** Un patrón que no se puede escribir como regla no se puede probar, y cada indicador es una transformación del mismo precio.

### 04. ¿Funciona el análisis técnico? Probarlo con estadística

Cómo convertir una regla técnica en una hipótesis y qué dice la evidencia académica.

- La regla como hipótesis: ¿el rendimiento después de la señal es distinto del rendimiento sin señal?
- Prueba t, *bootstrap* y permutaciones sobre los rendimientos condicionados
- Momentum y reversión: los efectos con más evidencia
- Lo que encontraron los estudios clásicos sobre reglas de medias móviles y por qué se debilitó
- Fisgoneo de datos (*data snooping*): probar mil reglas y quedarse con la mejor
- Un mercado que aprende: la ventaja que desaparece cuando se publica

**Laboratorios**

- ¿Señal o suerte?: compara los rendimientos después de la señal del cruce con los de mil señales al azar y mira el valor p
- Mil reglas: prueba mil combinaciones de medias sobre datos aleatorios y mira cuántas parecen rentables

**La idea clave:** Una regla tiene ventaja solo si le gana a lo que haría el azar con la misma cantidad de intentos.

## Parte 3 · Del indicador al sistema

Reglas completas de entrada y salida, las métricas para compararlas y un *backtesting* que no se engaña.

### 05. Anatomía de un sistema de *trading*

Entrada, salida, filtros y *stops*: las piezas de una estrategia escrita y las familias de estrategias.

- Universo, temporalidad y horario: qué se opera y cuándo
- Reglas de entrada y filtros de régimen
- Reglas de salida: *stop loss*, objetivo de ganancia, *stop* móvil y salida por tiempo
- Familias de estrategias: seguimiento de tendencia, ruptura, reversión a la media y *momentum*
- *Trading* de pares: de la cointegración (teoría en Finanzas cuantitativas) a la regla de entrada y salida
- Escribir la estrategia en pseudocódigo antes de programarla

**Laboratorios**

- Constructor de sistemas: arma la estrategia del curso eligiendo entrada, filtro y salida, y mira las operaciones sobre el gráfico
- Tendencia frente a reversión: corre las dos familias sobre un mercado en tendencia y uno lateral y mira cuál gana en cada uno
- Pares: mueve el umbral de entrada sobre el diferencial de dos acciones y mira cuántas operaciones salen y cuántas se cierran con pérdida

**La idea clave:** Un sistema es una lista completa de reglas: si una decisión queda a criterio, no es un sistema.

### 06. Las métricas de una estrategia

Cómo se lee el resultado de un *backtesting*: rendimiento, riesgo, caídas y estadísticas de operaciones.

- La curva de capital y la curva de caídas (*drawdown*)
- Rendimiento: CAGR, rendimiento por operación y expectativa matemática
- Riesgo y eficiencia: volatilidad, razones de Sharpe, Sortino y Calmar, y caída máxima
- Estadísticas de operaciones: tasa de acierto, factor de beneficio y relación ganancia-pérdida
- Comparar contra comprar y mantener
- El reporte reproducible: parámetros, versión de los datos y del código junto a cada resultado

**Laboratorios**

- Tablero de métricas: corre la estrategia del curso, mueve los costos y el deslizamiento y mira la curva de capital y la tabla de métricas
- Acierto frente a pago: combina tasa de acierto y relación ganancia-pérdida y mira qué combinaciones tienen expectativa positiva

**Prácticas**

- Programa en Python con *pandas* el *backtesting* vectorizado de un cruce de medias sobre precios históricos públicos de un índice, con una comisión por operación. Qué observar: cuánto cambia el Sharpe al pasar de cero costos a costos realistas

**La idea clave:** Una métrica sola engaña: rendimiento, riesgo y caída máxima se leen juntos y contra comprar y mantener.

### 07. Los sesgos del *backtesting*: por qué el pasado promete de más

Las formas en que un *backtesting* se engaña a sí mismo y las técnicas para detectarlas.

- Sesgo de anticipación (*look-ahead*): usar un dato que todavía no existía
- Sesgo de supervivencia: probar solo con las empresas que siguen listadas
- Sobreajuste: muchos parámetros, pocas operaciones
- Pruebas múltiples y el Sharpe deflactado
- Fuera de muestra, validación con ventana móvil (*walk-forward*) y validación cruzada purgada
- Monte Carlo sobre las operaciones: remuestrear para ver la caída máxima posible
- Superficie de parámetros: preferir mesetas a picos

**Laboratorios**

- Sobreajuste en vivo: agrega parámetros a la estrategia y mira cómo sube el resultado dentro de muestra y cae fuera de muestra
- *Walk-forward*: mueve el tamaño de las ventanas de optimización y de prueba y mira la curva de capital que solo usa datos del pasado
- Superficie de parámetros: recorre el mapa de calor del Sharpe por periodo de media rápida y lenta y distingue una meseta de un pico aislado

**La idea clave:** Todo *backtesting* está sesgado a favor; la pregunta es cuánto, y solo los datos fuera de muestra lo responden.

## Parte 4 · La plataforma de trading

La tecnología que convierte una estrategia en un sistema: arquitectura, datos, motor de simulación y latencia.

### 08. Arquitectura de un sistema de *trading* algorítmico

Las piezas de un sistema automático y cómo se hablan: datos, señal, riesgo previo a la orden, ejecución, conciliación y vigilancia.

- El ciclo: recibir datos, calcular la señal, verificar el riesgo, enviar la orden y conciliar
- Arquitectura por eventos: un bus de mensajes, componentes desacoplados y un reloj único (a fondo en Sistemas distribuidos)
- El estado del sistema: posiciones, órdenes abiertas, capital y qué pasa si se reinicia
- El módulo de riesgo previo a la orden como pieza separada de la estrategia
- Conexión con el bróker o la bolsa: API propia o FIX (el protocolo está en Sociedades de corretaje)
- Investigación y producción: el mismo código de señal en los dos ambientes
- Dónde corre: computadora propia, servidor virtual o nube

**Laboratorios**

- El ciclo del sistema: sigue una barra nueva por cada pieza, inyecta un dato tardío, una orden rechazada o un reinicio, y mira qué hace cada componente
- Diagrama vivo: conecta y desconecta componentes del bus de eventos y mira qué deja de funcionar

**La idea clave:** Un sistema de *trading* es un sistema de producción: el riesgo va en una pieza propia y lo que importa es lo que pasa cuando algo falla.

### 09. Datos para *trading*: *ticks*, almacenamiento y limpieza

Cómo se capturan, se guardan, se limpian y se reproducen los datos de mercado que alimentan la investigación y el robot.

- Qué se guarda: operaciones, cotizaciones, libro completo y eventos corporativos
- Sellos de tiempo, zonas horarias y sincronización de relojes (NTP y PTP)
- Guardar series de tiempo: archivos columnares (Parquet), bases de series de tiempo y kdb+ como ejemplo del mercado (a fondo en Bases de datos)
- Limpieza: precios fuera de rango, duplicados, huecos y operaciones canceladas
- Datos de punto en el tiempo: lo que se sabía cada día, sin revisiones posteriores
- Repetir el mercado (*market replay*): alimentar al sistema con el pasado como si fuera hoy
- *Pipelines* de datos diarios y su vigilancia (a fondo en Ingeniería de datos)

**Laboratorios**

- Limpieza de *ticks*: activa filtros sobre un día de datos con errores y mira cómo cambian las velas y la señal
- Relojes desfasados: desfasa los sellos de tiempo de dos fuentes unos milisegundos y mira cómo se invierte el orden de los eventos

**Prácticas**

- Guarda un año de precios públicos en Parquet y consúltalos con DuckDB desde Python. Qué observar: cuánto ocupan y cuánto tarda la consulta frente al mismo dato en CSV

**La idea clave:** El sistema solo es tan bueno como sus datos: hora correcta, sin errores y tal como se conocían en su momento.

### 10. Motores de *backtesting*: vectorizados y por eventos

Cómo está construido un simulador de estrategias, cómo simula las ejecuciones y por qué su diseño decide qué sesgos puede tener.

- Vectorizado: rápido para explorar, ciego a la ejecución
- Por eventos: barra por barra o *tick* por *tick*, con el mismo código que irá a producción
- Simular ejecuciones: precio de la siguiente barra, colas del libro, ejecuciones parciales y órdenes que no se llenan
- Modelos de costos y deslizamiento dentro del motor
- Ejemplos del mercado: Backtrader, vectorbt, Zipline y LEAN, qué hace bien cada uno
- Velocidad: paralelizar optimizaciones y reproducir resultados con semillas y versiones

**Laboratorios**

- Mismo sistema, dos motores: corre la estrategia en un motor vectorizado y en uno por eventos y mira dónde y por qué difieren los resultados
- Simulador de ejecución: cambia el supuesto de llenado (al cierre, a la siguiente apertura, en cola del libro) y mira cómo cambia la curva de capital

**Prácticas**

- Escribe en Python un motor por eventos mínimo (cola de eventos, estrategia, simulador de órdenes y cartera) y compáralo con una biblioteca pública de *backtesting* sobre los mismos datos. Qué observar: si los dos dan el mismo número de operaciones y, si no, qué supuesto los separa

**La idea clave:** El motor de *backtesting* es un modelo del mercado: sus supuestos de ejecución valen tanto como la estrategia.

### 11. Latencia, colocación y alta frecuencia

Dónde se van los microsegundos entre el dato y la orden, quién paga por recortarlos y quién no necesita hacerlo.

- Del *tick* a la orden (*tick-to-trade*): medir cada tramo de la latencia
- Colocación en el centro de datos de la bolsa, conexiones cruzadas y enlaces de microondas
- La pila rápida: protocolos binarios, *kernel bypass* y FPGA en una mirada (las redes a fondo están en Redes de computadoras)
- Estrategias de alta frecuencia: creación de mercado (*market making*) y arbitraje de latencia
- *Jitter* y la cola de la distribución: por qué importa el peor caso y no el promedio
- Cuándo no importa: estrategias diarias y el costo de una infraestructura que no se necesita

**Laboratorios**

- Carrera por la cola: dos operadores ven el mismo precio; mueve la latencia de cada uno y mira quién llega primero al libro y cuánto gana o pierde el lento
- Presupuesto de latencia: reparte microsegundos entre red, decodificación, señal, riesgo y envío, y mira el *tick-to-trade* y su variación

**Prácticas**

- Conéctate con Python al WebSocket público de datos de mercado de una plataforma de criptoactivos (Binance o Coinbase como ejemplos del mercado) y registra el sello de tiempo del servidor y el de tu computadora en cada mensaje. Qué observar: la distribución de la diferencia, su cola y cómo cambia con tu red

**La idea clave:** La latencia es una carrera solo para algunas estrategias; para el resto, lo que importa es que sea estable y medida.

## Parte 5 · Ejecución y riesgo

Cómo llevar la orden al mercado sin regalar la ventaja, y cuánto arriesgar en cada operación y en la cartera.

### 12. Algoritmos de ejecución: TWAP, VWAP, POV y déficit de implementación

Cómo se trocea una orden grande en el tiempo para no mover el precio, con las fórmulas de cada algoritmo.

- El problema: comprar mucho sin que el mercado lo note
- TWAP: repartir por igual en el tiempo
- VWAP: seguir la curva de volumen del día
- Participación (POV): una fracción fija del volumen negociado
- Déficit de implementación y el modelo de Almgren y Chriss: costo de impacto frente a riesgo de esperar
- Órdenes iceberg, enrutamiento inteligente y lugares oscuros (*dark pools*) en una mirada (el enrutamiento y la mejor ejecución están en Sociedades de corretaje)

**Laboratorios**

- Ejecutor en vivo: compra cien mil acciones con TWAP, VWAP y POV sobre un día simulado y mira la curva de ejecución y el precio promedio de cada uno
- Frontera de Almgren y Chriss: mueve la aversión al riesgo y mira cómo cambia la trayectoria óptima y el costo esperado

**La idea clave:** Ejecutar es elegir entre pagar impacto ahora o asumir riesgo de precio después.

### 13. Costos de transacción, impacto de mercado y análisis de ejecución (TCA)

Cómo medir lo que realmente costó operar y devolver ese costo al *backtesting*.

- Costos explícitos e implícitos: comisión, *spread*, impacto y costo de oportunidad
- Precio de llegada y otras referencias: VWAP del día, cierre y punto medio
- Impacto de mercado: la ley de la raíz cuadrada y el impacto temporal y permanente
- El análisis de costos de transacción (TCA) antes y después de operar
- Cerrar el ciclo: calibrar el modelo de costos del *backtesting* con las ejecuciones reales
- Capacidad de una estrategia: cuánto capital soporta antes de que el impacto se coma la ventaja

**Laboratorios**

- Reporte TCA: carga las ejecuciones simuladas de una semana y mira el deslizamiento contra cada referencia, por hora del día y por tamaño
- Capacidad: sube el capital de la estrategia del curso y mira cuándo el impacto vuelve negativo el rendimiento

**Prácticas**

- Descarga una muestra gratuita de datos de libro de órdenes de LOBSTER y calcula en Python el costo de comprar mil acciones a mercado en distintos momentos del día. Qué observar: cuánto cambia el costo entre la apertura, el mediodía y el cierre

**La idea clave:** Una estrategia que no mide sus costos reales está probando otra estrategia.

### 14. Tamaño de posición, criterio de Kelly y riesgo de ruina

La misma estrategia puede crecer o quebrar según cuánto se arriesga en cada operación.

- Riesgo fijo por operación: el porcentaje de la cuenta y la distancia al *stop*
- Tamaño por volatilidad: posiciones con ATR y volatilidad objetivo
- El criterio de Kelly: la fracción que maximiza el crecimiento
- Medio Kelly y por qué nadie usa Kelly completo
- Riesgo de ruina y la matemática de las caídas: perder 50 % exige ganar 100 %
- Apalancamiento y margen: cuándo el bróker cierra la posición (el margen a fondo está en Sociedades de corretaje)

**Laboratorios**

- Simulador de Kelly: mueve la fracción arriesgada de una apuesta con ventaja y mira mil trayectorias de capital, con la mediana y las ruinas
- Riesgo de ruina: combina tasa de acierto, relación ganancia-pérdida y riesgo por operación y mira la probabilidad de perder la mitad de la cuenta

**La idea clave:** Sin control del tamaño, una ventaja real puede llevar a la ruina.

### 15. Cartera de estrategias, regímenes y degradación

Combinar estrategias poco correlacionadas, reconocer cuándo el mercado cambió y cuándo apagar un sistema.

- Diversificar entre mercados, temporalidades y familias de estrategias
- Correlación entre curvas de capital y asignación por riesgo
- Regímenes de mercado: tendencia, rango y volatilidad alta
- Degradación: la estrategia que deja de funcionar y cómo distinguirla de una mala racha
- Criterios de apagado definidos antes de operar y vigilados por el sistema
- El diario de operaciones y la psicología del operador sistemático

**Laboratorios**

- Combina estrategias: asigna pesos a tres sistemas y mira la caída máxima de la cartera frente a la de cada uno
- ¿Mala racha o degradación?: compara la caída actual de un sistema con su distribución histórica y decide si se apaga

**La idea clave:** Se decide de antemano, con números, cuándo un sistema dejó de funcionar.

## Parte 6 · Robots en producción

La estrategia convertida en un programa que opera solo, en plataformas y APIs de práctica, con aprendizaje automático cuando aporta y con los controles que exige la experiencia.

### 16. Robots en MQL para MetaTrader

La estrategia del curso como asesor experto (*Expert Advisor*) en la plataforma más usada en divisas y CFD.

- La plataforma: terminal, cuentas de práctica, símbolos y el editor
- MQL5 en lo esencial: tipos, funciones y el modelo de eventos (`OnInit`, `OnTick`, `OnDeinit`)
- Indicadores con manejadores (`iMA`, `iATR`) y lectura de barras
- Enviar, modificar y cerrar órdenes con `CTrade`
- Tamaño de posición y *stops* dentro del asesor
- El probador de estrategias: modelos de *ticks*, optimización y sus trampas

**Laboratorios**

- Eventos de un asesor experto: avanza *tick* a *tick* y mira qué función se ejecuta y qué decide el robot
- Optimización en el probador: mira la tabla de resultados por parámetro y elige la combinación robusta, no la mejor

**Prácticas**

- Instala MetaTrader 5 con una cuenta de práctica, compila un asesor de cruce de medias y córrelo en el probador de estrategias. Qué observar: cuánto cambia el resultado entre el modelo de precios de apertura y el de todos los *ticks*

**La idea clave:** El probador de la plataforma también se sobreajusta: optimizar es buscar estabilidad, no el máximo.

### 17. Robots en Python con APIs de práctica

La misma estrategia en Python, del motor por eventos a una cuenta de práctica por API, con registros, reintentos y pruebas.

- Plataformas y APIs de práctica: REST para órdenes, WebSocket para precios y eventos (ejemplos del mercado: Alpaca, Interactive Brokers)
- Autenticación, límites de uso, idempotencia y confirmaciones (a fondo en Backend y APIs)
- Pasar del motor de *backtesting* a la ejecución con el mismo código de señal
- Programación, reintentos, registros estructurados y alertas: que el robot corra solo y deje rastro
- Conciliar con el bróker: posiciones y órdenes propias frente a las del bróker
- Pruebas del robot: unitarias de la señal y de extremo a extremo con un mercado simulado
- Contenedores y despliegue sin interrumpir el mercado

**Laboratorios**

- Editor de estrategia: modifica la función de señal en Python y mira el *backtesting* y las órdenes que generaría en el día
- Robot en simulación: corre el robot sobre un mercado simulado en vivo, corta la conexión con el bróker y mira su registro, sus reintentos y la conciliación al volver

**Prácticas**

- Con Python y una biblioteca pública de *backtesting*, prueba la estrategia del curso sobre datos históricos públicos y luego conéctala a una cuenta de práctica gratuita de algún bróker con API. Qué observar: las diferencias entre los precios supuestos por el *backtesting* y los que se obtienen en la práctica

**La idea clave:** El mismo código de señal en la prueba y en la ejecución: si son distintos, se prueba otra cosa.

### 18. Señales con aprendizaje automático y su paso a producción

Cuándo un modelo aporta a una estrategia, cómo se etiquetan y validan los datos financieros, y qué cambia al ponerlo a operar.

- Qué puede aprender un modelo de los precios y por qué la relación señal-ruido es tan baja
- Variables (*features*): rendimientos, volatilidad, indicadores y libro de órdenes
- Etiquetar: horizonte fijo frente a triple barrera
- Validar sin filtrar el futuro: validación cruzada purgada y con embargo
- Metaetiquetado: el modelo que decide el tamaño, no la dirección
- En producción: versiones del modelo, vigilancia de la deriva y reentrenamiento (a fondo en MLOps; los modelos generales, en Datos e IA)

**Laboratorios**

- Fuga de información: entrena un modelo con validación cruzada normal y con purga, y mira cuánto se desinfla el resultado
- Deriva: mira las predicciones de un modelo durante un cambio de régimen y decide cuándo la alerta debe apagarlo

**Prácticas**

- Con Python y *scikit-learn*, entrena un clasificador sobre variables de precios públicos con validación cruzada normal y con una partición temporal. Qué observar: cuánto cae la exactitud al respetar el orden del tiempo

**La idea clave:** En finanzas, un modelo que valida demasiado bien casi siempre está viendo el futuro.

### 19. Operar en producción: controles, vigilancia, fallas y regulación

Lo que sale mal cuando un robot opera solo, los controles y la vigilancia que lo contienen y las reglas que aplican.

- Controles antes de la orden: tamaño máximo, pérdida diaria, número de órdenes y precio razonable
- El interruptor de apagado (*kill switch*) y quién puede usarlo
- Vigilancia: métricas, tableros, alertas, conciliación con el bróker y revisión diaria
- Caso Knight Capital (2012): 45 minutos, código viejo y más de 400 millones de dólares perdidos
- El *flash crash* de 2010: robots que se retroalimentan y los cortacircuitos del mercado
- Regulación en una línea: manipulación, *spoofing* y los controles que se exigen a quien opera con algoritmos
- Lista de verificación antes de pasar de práctica a dinero real, y por qué muchos no deberían pasar

**Laboratorios**

- Controles en capas: activa o desactiva cada control y lanza una falla (un bucle de órdenes, un precio erróneo) y mira cuánto se pierde
- El día de Knight Capital: reproduce la secuencia simulada y mira en qué minuto lo habría detenido cada control

**La idea clave:** Los controles de riesgo de un robot se escriben antes que la estrategia y no se pueden desactivar desde ella.
