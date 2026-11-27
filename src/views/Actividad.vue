<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      #Actividad                
      <ActividadController :cuestionario="cuestionario"/>
  
  </template>

<script>
import ActividadController from '@ecored-sena/boulder-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Misión acondicionamiento: de la señal al control',
      titulo: 'Cuestionario',
      introduccion:
        '<b>Objetivo:</b> evaluar y reforzar su capacidad para identificar los principios del acondicionamiento de señales, la conversión y representación digital, los circuitos eléctricos básicos y los elementos de los sistemas automáticos de control, aplicados a procesos industriales.',
      barajarPreguntas: true,
      titulo_aprobado: '¡EXCELENTE!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      mensaje_aprobado:
        '¡Excelente! Ha superado la actividad y demuestra sólidos conocimientos sobre los sensores, la medición, la adquisición de señales y los sistemas electrónicos básicos de control.',
      mensaje_reprobado:
        'No ha superado la actividad. Le recomendamos volver a revisar el componente formativo e intentar nuevamente la actividad didáctica.',
      preguntas: [
        {
          id: 1,
          texto:
            '¿Cuál es el propósito principal del acondicionamiento de señales provenientes de sensores?',
          imagen: '@/assets/actividad/imagen1.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Eliminar la información relacionada con la variable física.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Adaptar las características de la señal para facilitar su adquisición y procesamiento.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Reemplazar el sensor por un elemento de actuación.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Convertir todas las señales en señales de potencia.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El acondicionamiento adapta la señal proveniente del sensor para que pueda ser adquirida, interpretada y utilizada por el sistema electrónico.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 2,
          texto:
            'En la cadena de adquisición de información, ¿qué función cumple el transductor?',
          imagen: '@/assets/actividad/imagen1.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Captar directamente todas las variables del proceso sin generar señales.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Almacenar los datos del sistema de control.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Transformar una señal de entrada relacionada con cantidades físicas en una señal de salida, modificada o no.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Ejecutar la acción final sobre el proceso.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Muy bien. El transductor recibe una señal relacionada con una o más cantidades físicas y la convierte en una señal de salida.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 3,
          texto:
            '¿Por qué puede ser necesario acondicionar una señal antes de enviarla al procesador?',
          imagen: '@/assets/actividad/imagen1.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Porque puede ser demasiado pequeña, demasiado grande o no cumplir los requerimientos eléctricos del procesador.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Porque los sensores no generan señales eléctricas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Porque el procesador solo trabaja con señales mecánicas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Porque toda señal debe eliminarse antes de procesarse.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Algunas señales no presentan inicialmente las condiciones eléctricas requeridas, por lo que deben adaptarse antes de su procesamiento.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 4,
          texto: '¿Qué permite obtener un divisor de voltaje?',
          imagen: '@/assets/actividad/imagen1.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Una corriente constante sin relación con las resistencias.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Una señal binaria a partir de cualquier variable física.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Una tensión de salida a partir de una tensión de entrada y elementos resistivos.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'La activación automática de un relé.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Muy bien. El divisor de voltaje utiliza elementos resistivos para obtener una tensión de salida cuyo valor depende de la relación entre las resistencias.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 5,
          texto:
            '¿En qué situación resulta especialmente útil el puente de Wheatstone dentro del acondicionamiento de señales?',
          imagen: '@/assets/actividad/imagen2.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Cuando se requiere convertir directamente una señal digital en una señal de voz.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Cuando se trabaja con sensores cuya resistencia cambia por una variación de la variable física.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto:
                'Cuando se necesita eliminar la resistencia de un circuito.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cuando se desea sustituir el sistema de procesamiento.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El puente de Wheatstone permite relacionar variaciones de resistencia con una respuesta eléctrica medible, útil en sensores cuya resistencia cambia con la variable física.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 6,
          texto:
            '¿Cuál es la diferencia principal entre una señal análoga y una señal digital?',
          imagen: '@/assets/actividad/imagen2.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'La señal análoga utiliza únicamente dos estados y la digital varía continuamente.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Ambas representan información exclusivamente mediante valores continuos.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'La señal análoga es continua y la digital utiliza valores discretos.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto:
                'La señal digital no puede ser procesada por circuitos electrónicos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Muy bien. La señal análoga puede asumir diferentes valores dentro de un intervalo, mientras que la digital representa información mediante valores discretos.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 7,
          texto:
            'En un sistema digital, ¿qué representan generalmente los niveles lógicos 0 y 1?',
          imagen: '@/assets/actividad/imagen2.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Estado bajo y estado alto, respectivamente.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Dos valores de temperatura.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'La tensión de entrada y la resistencia de salida.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Dos señales análogas continuas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Los niveles lógicos permiten representar estados: el 0 corresponde al estado bajo y el 1 al estado alto.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 8,
          texto:
            '¿Qué característica distingue al sistema binario del sistema decimal?',
          imagen: '@/assets/actividad/imagen2.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Utiliza diez símbolos, del 0 al 9.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Utiliza únicamente los símbolos 0 y 1.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Representa exclusivamente valores negativos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'No permite representar medidas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Muy bien. El sistema binario utiliza dos símbolos, 0 y 1, que corresponden a los estados lógicos empleados por los sistemas electrónicos digitales.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 9,
          texto: '¿Cuál es la función de un conversor análogo-digital (ADC)?',
          imagen: '@/assets/actividad/imagen3.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Transformar una señal análoga en una representación digital.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Convertir códigos binarios en movimiento mecánico.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Eliminar las variaciones de la variable física.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Aumentar la potencia de todos los sensores.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'El ADC transforma la señal análoga en una representación digital que puede ser procesada por un sistema electrónico.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 10,
          texto:
            '¿Qué determina la resolución de un conversor análogo-digital?',
          imagen: '@/assets/actividad/imagen3.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La cantidad de sensores conectados al circuito.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'La velocidad de movimiento del elemento de actuación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'La capacidad para diferenciar distintos niveles de la señal de entrada.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'El número de relés instalados en el sistema.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Muy bien. La resolución determina cuántos niveles distintos puede representar el conversor; una mayor cantidad de bits permite representar más niveles.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 11,
          texto:
            'Según la Ley de Ohm, ¿cuál es la relación entre tensión, corriente y resistencia?',
          imagen: '@/assets/actividad/imagen3.png',
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'V = I × R.', esCorrecta: true },
            { id: 'b', texto: 'V = I + R.', esCorrecta: false },
            { id: 'c', texto: 'I = V × R.', esCorrecta: false },
            { id: 'd', texto: 'R = V × I.', esCorrecta: false },
          ],
          mensaje_correcto:
            'La Ley de Ohm establece que la tensión eléctrica es igual al producto de la corriente por la resistencia.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 12,
          texto:
            'En un divisor de tensión con dos resistencias iguales, si la tensión de entrada es de 10 V, ¿qué tensión de salida se obtiene según el ejemplo del componente?',
          imagen: '@/assets/actividad/imagen3.png',
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: '10 V.', esCorrecta: false },
            { id: 'b', texto: '2 V.', esCorrecta: false },
            { id: 'c', texto: '5 V.', esCorrecta: true },
            { id: 'd', texto: '20 V.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Muy bien. Cuando las dos resistencias tienen el mismo valor, la tensión se divide en partes iguales; para una entrada de 10 V, la salida es de 5 V.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 13,
          texto:
            '¿Qué ocurre en un puente de Wheatstone cuando se presenta una variación de resistencia en el sensor?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Se elimina la señal de salida del circuito.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Puede producirse un desequilibrio del puente y una diferencia de potencial.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto:
                'El sistema convierte automáticamente la resistencia en una señal de voz.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Se desconectan todos los elementos electrónicos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La variación de resistencia puede generar un desequilibrio en el puente y una diferencia de potencial que sirve como información para el procesamiento.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 14,
          texto:
            'En un sistema automático de control, ¿cuál es la función del elemento de procesamiento?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Detectar directamente la variable física.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Preparar mecánicamente el producto.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Interpretar la señal y determinar la respuesta correspondiente.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Ejecutar por sí solo todas las acciones físicas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Muy bien. El elemento de procesamiento interpreta la señal recibida y determina la respuesta que debe generar el sistema.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 15,
          texto:
            '¿Cómo se expresa la relación básica entre las señales de entrada y salida de un sistema electrónico de control?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Salida → entrada → eliminación.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Entrada → procesamiento → salida.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Procesamiento → sensor → variable física.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Actuación → entrada → desconexión.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La señal de entrada es recibida por el sistema, se procesa y da lugar a una señal de salida como respuesta.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 16,
          texto:
            '¿Cuándo se activa la salida de una compuerta lógica AND de dos entradas?',
          imagen: '@/assets/actividad/imagen4.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Cuando ambas entradas están en estado lógico 1.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Cuando al menos una entrada está en estado lógico 1.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Cuando las dos entradas están en estado lógico 0.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cuando no recibe ninguna entrada.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Muy bien. La salida de una compuerta AND se activa únicamente cuando todas sus entradas se encuentran activas.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 17,
          texto: '¿Qué condición activa la salida de una compuerta lógica OR?',
          imagen: '@/assets/actividad/imagen5.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Únicamente cuando todas las entradas están en 0.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Cuando al menos una de las entradas presenta el estado 1.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Solo cuando las entradas tienen valores diferentes.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cuando se elimina la señal de entrada.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La compuerta OR genera una salida activa cuando una o ambas entradas presentan el estado lógico 1.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 18,
          texto:
            '¿Cuál es la función de un relé dentro de un sistema de control?',
          imagen: '@/assets/actividad/imagen5.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Convertir una señal análoga en un código binario.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Medir directamente la temperatura del proceso.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Eliminar la necesidad de circuitos de salida.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Relacionar un circuito de control con otro circuito que se requiere activar o desactivar.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Muy bien. El relé funciona como interfaz entre el circuito de control y otro circuito, mediante una bobina que modifica la posición de sus contactos.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 19,
          texto:
            'En el ejemplo de una máquina que requiere protección cerrada y operador autorizado, ¿qué condición lógica permite habilitarla?',
          imagen: '@/assets/actividad/imagen5.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Sensor A = 1 OR Sensor B = 1.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Sensor A = 0 AND Sensor B = 0.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Sensor A = 1 AND Sensor B = 1.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Sensor A = 0 OR Sensor B = 0.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'La máquina puede iniciar únicamente cuando las dos condiciones están activas: protección cerrada y operador autorizado.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
        {
          id: 20,
          texto:
            '¿Cuál secuencia representa la integración de sensores y sistemas electrónicos de control desde la captación hasta la acción?',
          imagen: '@/assets/actividad/imagen5.png',
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Actuación → control → sensor → variable física.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Variable física → sensor → acondicionamiento → procesamiento → control → actuación.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Procesamiento → variable física → desconexión → sensor.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Conversión → eliminación de señal → actuación → captación.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            '¡Excelente! La secuencia integra la captación de la variable, la adaptación y el procesamiento de la señal, la decisión de control y la actuación sobre el proceso.',
          mensaje_incorrecto:
            'Revise nuevamente el contenido del componente formativo y vuelva a intentarlo.',
        },
      ],
      mensaje_final_aprobado:
        '¡Excelente! Ha superado la actividad y demuestra sólidos conocimientos sobre el acondicionamiento de señales, la conversión y representación digital, los circuitos eléctricos y los sistemas automáticos de control.',
      mensaje_final_reprobado:
        'No ha superado la actividad. Le recomendamos volver a revisar el componente formativo e intentar nuevamente la actividad didáctica.',
    },
  }),
}
</script>

<style lang="sass"></style>
