![](http://i.imgur.com/Ed7bYaf.png)

# Participante
Contiene a las personas que participaron de los encuentros. Esta tabla será la única que se esconderá para el análisis, manteniendo de esta manera el anonimato de las personas. El número de Carnet (del plástico, no el RUT) y el teléfono serán exigidos solo a los **Encargados del Encuentro**.
Rut no es llave para proteger a la identidad de la persona al aislar esta tabla.

 * **id**
 * Rut
 * Nombre
 * Apellido
 * Correo
 * NumeroCarnet
 * Telefono


# Participa
Como no se tendrá acceso a los datos de los participantes directamente, esta tabla contiene la información que serviría para la estadística, la cuál se podría tener en consideración por características de los participantes.
Ocupación para el caso de la Universidad de Chile serán los estamentos: estudiantes, académicos, funcionarios y egresados mientras que Origen serán las facultades.

 * **Participante_id**
 * **Encuentro_id**
 * **Ocupacion_id**
 * **Origen_id**

# Encuentro
Contiene los encuentros, su fecha, lugar, encargado y tipo. Este último corresponde, en el caso de la Universidad de Chile, a los 4 tipos internos que se han decidido: _Autoconvocados_ , _Por gremio_ , _Transversales temáticos_ y _De Facultad_ .

 * **id**
 * FechaInicio
 * FechaFin
 * TipoDeEncuentro
 * Lugar
 * Encargado_id

# ConfiguracionDelEncuentro
Contiene el nombre de la organización que preside los encuentros y la descripción del proceso.
Al hacer _Join_ con _Ocupacion_, _Origen_, _Lugar_, _Tema_ y _TipoDeEncuentro_ se tienen las opciones que mostrará la interfaz a los usuarios. 

 * **id**
 * Organizador
 * Descripción

# Ocupacion
Guarda las opciones de Ocupación de los Participantes. Para la Universidad de Chile corresponde al estamento de la persona.

 * **id**
 * Ocupacion
 * ConfiguracionDelEncuentro_id

# Origen
Guarda las opciones de Origen de los Participantes. Para la Universidad de Chile corresponde a la Facultad de la persona.

 * **id**
 * Origen
 * ConfiguracionDelEncuentro_id

# Lugar
Guarda las opciones de Origen de los Encuentros. Para la Universidad de Chile corresponde a las Facultades y "Otros".

 * **id**
 * Lugar
 * ConfiguracionDelEncuentro_id

# TipoDeEncuentro
Guarda las opciones de Tipo de los Encuentros. Para la Universidad de Chile corresponde a _Autoconvocados_ , _Por gremio_ , _Transversales temáticos_ y _De Facultad_ .

 * **id**
 * Tipo
 * ConfiguracionDelEncuentro_id

# Tema
Contiene el Enunciado del tema a tratar más el Contexto de la pregunta, en el caso de la Universidad de Chile, la contextualización del tema con respecto a la reforma.

 * **id**
 * Tema
 * Contexto
 * ConfiguracionDelEncuentro_id
  
# ItemTema
Contiene el tipo de respuesta que tendrá enlazado el tema. Por ahora se tienen pensado 2 tipos:
  * Pregunta, valoración, fundamento.
  * Pregunta, Propuesta. 

 * **id**
 * Pregunta
 * PreguntasPropuestas
 * Tema_id
 
# RespuestaItem
Guarda la respuesta de los ítems de cada encuentro.
RespuestaOpciones contiene el nivel de aceptación del contexto.
Fundamento contiene el por qué se le da la valoración anterior.
Propuesta contiene la síntesis de los participantes.

 * **id**
 * ItemTema_id
 * Encuentro_id
 * RespuestaOpciones
 * Fundamento
 * Propuesta