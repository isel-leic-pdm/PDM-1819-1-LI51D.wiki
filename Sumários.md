**Aulas**
* [Aula 01 (13-09-2018) - Apresentação](#aula-01)
* [Aula 02 (14-09-2018) - Aula prática](#aula-02)
* [Aula 03 (20-09-2018) - Aula prática](#aula-03)
* [Aula 04 (21-09-2018) - _Kotlin Tour_](#aula-04)
* [Aula 05 (27-09-2018) - _Kotlin Tour_](#aula-05)
* [Aula 06 (28-09-2018) - Ambiente de desenvolvimento](#aula-06)
* [Aula 07 (04-10-2018) - Activities - Introdução](#aula-07)
* [Aula 08 (11-10-2018) - Activities - _User Tasks_ e _BackStack_](#aula-08)
* [Aula 09 (12-10-2018) - Aula Prática - _UserTasks_ e _BackStack_](#aula-09)
* [Aula 10 (18-10-2018) - Aula 10 - Análise da solução do exercício da aula 09](#aula-10)
* [Aula 11 (19-10-2018) - Aula 11 - _View Model_ e _Live Data_](#aula-11)
* [Aula 12 (25-10-2018) - Aula 12 - Pedidos HTTP com a biblioteca Volley](#aula-12)
* [Aula 13 (26-10-2018) - Aula 13 - Aula Prática](#aula-13)

---

## <a name="aula-01">Aula 01 - Apresentação</a>
_13-09-2018 (14h00/15h30 - G.0.15)_

* Apresentação da disciplina de Programação em Dispositivos Móveis -- PDM
* Plataforma Android
* Linguagem Kotlin

**Recursos**
* [Kotlin language Home](https://kotlinlang.org/docs/reference/)
* [Android Studio 3.2 RC 3](https://developer.android.com/studio/preview/)
* [TPC 01](TPC#tpc-01)

----

## <a name="aula-02">Aula 02 - Aula prática</a>
_14-09-2018 (15h30/18h30 - LS2)_

* Aula prática. Resolução dos kotlin koans

**Recursos**
* [Kotlin language Home](https://kotlinlang.org/docs/reference/)
* [TPC 01](TPC#tpc-01)

---
## <a name="aula-03">Aula 03 - Aula prática</a>
_20-09-2018 (14h00/15h30 - G.0.15)_

* Aula prática. Resolução dos kotlin koans


**Recursos**
* [Kotlin language Home](https://kotlinlang.org/docs/reference/)
* [TPC 01](TPC#tpc-01)

---
## <a name="aula-04">Aula 04 - _Kotlin Tour_</a>
_21-09-2018 (15h30/18h30 - LS2)_


* Implementação da [primeira parte do trabalho de Laboratório de Software do semestre de Varão 17/18](https://github.com/isel-leic-ls/1718-2-common/wiki/Phase-1), como forma de apresentar a linguagem kotlin
  * Registo de comandos 
  * Obtenção de uma instância de comando 
  * Implementação dos respetivos testes unitátios

**Recursos**
* [Kotlin language Home](https://kotlinlang.org/docs/reference/)
* [Enunciado do Trabalho de LS]((https://github.com/isel-leic-ls/1718-2-common/wiki/Phase-1))
* [Código da aula](https://github.com/isel-leic-pdm/PDM-1819-1-LI51D/commit/cc177d8f2d35474e8e1575947b516c6105965622)

---
## <a name="aula-05">Aula 05 - _Kotlin Tour_</a>
_27-09-2018 (14h00/15h30 - G.0.15)_


* Implementação da [primeira parte do trabalho de Laboratório de Software do semestre de Varão 17/18](https://github.com/isel-leic-ls/1718-2-common/wiki/Phase-1), como forma de apresentar a linguagem kotlin
  * _Parsing_ dos argumentos dos comandos
  * Execução de comandos
  * Implementação dos respetivos testes unitátios


**Recursos**
* [Kotlin language Home](https://kotlinlang.org/docs/reference/)
* [Enunciado do Trabalho de LS]((https://github.com/isel-leic-ls/1718-2-common/wiki/Phase-1))
* [Código da aula](https://github.com/isel-leic-pdm/PDM-1819-1-LI51D/commit/1a8ae3f7c8e0b694302ad22ae2ee47a742625669)

---

## <a name="aula-06">Aula 06 - Aula prática - Ambiente de desenvolvimento</a>
_28-09-2018 (15h30/18h30 - LS2)_

* Configuração do ambiente de desenvolvimento
  * Instalar Android Studio 3.2 
  * Criar 3 _Virtual Devices_
    * Nexus 6 - API 27
    * Nexus 5 - API 23
    * Nexus 4 - API 19

* Criar projeto com _Empty Activity_
* Correr a aplicação em cada um dos _devices_ criados
* Alterar o ficheiro `activity_main.xml` de modo a que a activity tenha dois botões: um de incremento e outro de decremento, que alteram o valor numérico presente numa `textView`

**Recursos**
* [Android Studio Download](https://developer.android.com/studio/)

---

## <a name="aula-07">Aula 07 - Activities - Introdução</a>
_04-10-2018 (14h00/15h30 - LH3)_

* Desenvolvimento de aplicações em Android: Introdução
* Inversion of Control: consequências
* Componente Activity: introdução
    * Ciclo de vida
       * `onCreate`
    * Preservação de estado de apresentação
        * `onSaveInstanceState`
        * `onRestoreInstanceState`
        
* Manutenção de estado de apresentação durante reconfigurações
  * Salvando-o através de `onSaveInstanceState`
        - Contrato a suportar pelos dados a salvar: `Parcelable`
    
* Especificação de recursos (_resources_) da aplicação:
    * Layouts: Definição da UI das Activities
        - Utilização de `ConstraintLayout` para definição da UI 
    * Em função da língua
    * Em função da orientação do dispositivo

**Recursos**
* [Código da aula](https://github.com/isel-leic-pdm/PDM-1819-1-LI51D/commit/5c8362a8c4a495c1b8e7533f746a62d847c9e381)
* [Recursos em Android](https://developer.android.com/guide/topics/resources/providing-resources)
* [ConstraintLayout](https://developer.android.com/training/constraint-layout/)
* [Parcelable](https://developer.android.com/reference/android/os/Parcelable)

---

## <a name="aula-08">Aula 08 - Activities - UserTasks e BackStack</a>
_11-10-2018 (14h00/15h30 - LH3)_

* Navegação entre _Activities_
  * _User Task_
    * Coleção de _Activities_ que o utilizador    inteage para realizar uma certa tarefa.
    * As _Ativities_ estão organizadas num _stack_:  O   **_Back Stack_**
  * _Intents_
    * É um obbjeto mensagem, através do qual se solicita uma ação de outro componente da plataforma (pode estar na mesma aplicaçao ou em outra qualquer)
  * Podem ser usados para:
    * Iniciar uma atividade - (Exº: `startActivity`)
    * Iniciar um serviço - (Exº: `startService`)
    * Difundir um _broadcast_ - (Exº: `sendBroadcast`)
  * Podem ser: 
    * Explícitos: Especificam a aplicação e o componente que satisfaz o _Intent_ e a ação a realizar
    * 
    Explícitos: Apenas especificam a ação a realizar

* Exemplo prático: `MainActivity` lança `Activity2` de forma explícita 

**Recursos**
 * [_Tasks_ e _Back Stack_](https://developer.android.com/guide/components/activities/tasks-and-back-stack)
 * [Intents: implícitos e explícitos](https://developer.android.com/guide/components/intents-filters)
 * [Código da aula](https://github.com/isel-leic-pdm/PDM-1819-1-LI51D/commit/826bfcbbfcd6cd6c4fdf4d170fd891414190d648)

---

## <a name="aula-09">Aula 09 - Aula prática - Activities e Intent</a>
_12-10-2018 (15h30/18h30 - LS2)_

* Objetivo da aula prática: Criar aplicação com 4 activities:
    * `A` e `B` são activities que podem ser lançadas do _Home Screen_
    * A tem uma caixa de texto e um botão para abrir uma nova activity, `A1`
      * Se a caixa de texto tiver texto lança a activity `A1``
        * Se a caixa de texto não tiver texto mostra uma mensagen através de um _Toast_, indicando que é necessário preencher a caixa de texto.
    * `B` tem um botão para lançar a activity `B1`. 
    * `B1` tem uma caixa de texto e 2 botões: **OK** e **Cancel**
        * Quando é premido o botão de **OK**:
          * Se a caixa de texto não estiver vazia, retorna como resultado `Activity.RESULT_OK` e o texto da presente na caixa de texto é enviado como dados extra no `Intent` retirnado.
          * Se a caixa de texto não tiver texto mostra uma mensagen através de um _Toast_, indicando que é necessário preencher a caixa de texto.
        * Quando é premido o botão de **Cancel** retorna como resultado `Activity.RESULT_CANCELED`
      * Quando receber o resultado da execução de `B1`, `B` mostra numa `TextView` o texto retornado, caso o resultado seja `Activity.RESULT_OK` ou um `Toast` indicando que o utilizador cancelou a operação, caso o retorno seja `Activity.RESULT_CANCELED`.

**Recursos**
 * [&lt;Activity&gt; element on manifest](https://developer.android.com/guide/topics/manifest/activity-element)
 * [_Introduction to Activities_](https://developer.android.com/guide/components/activities/intro-activities)
    * [_The activity lifecycle_](https://developer.android.com/guide/components/activities/activity-lifecycle)
    * [_Tasks and back stack_](https://developer.android.com/guide/components/activities/tasks-and-back-stack)
* [Start an Activity](https://developer.android.com/training/basics/firstapp/starting-activity)
* [Getting a Result from an Activity](https://developer.android.com/training/basics/intents/result)
* [_Toats Overview_](https://developer.android.com/guide/topics/ui/notifiers/toasts)

---

## <a name="aula-10">Aula 10 - Análise da solução do exercício da aula 09</a>
_18-10-2018 (14h00/15h30 - LH3)_

* Análise da solução do exercício prático da aula 9.

**Recursos**
* [Código da aula](https://github.com/isel-leic-pdm/PDM-1819-1-LI51D/commit/fd9f67c354acfc6ad164f74fca3e41639c7898c9)

---

## <a name="aula-11">Aula 11 - _View Model_ e _Live Data_</a>
_19-10-2018 (15h30/18h30 - LS2)_

**Parte 1**
* _Android Architecture Components_
    * _View Model_
      * Armazenamento de dados relacionados com a UI (_Activities_), tendo em consideração o cíclo de vida da _Activity_
    * _Live Data_
        * Contentor de dados observável, tendo em consideração o cíclo de vida o observador. Apenas são notificados observadores ativos.

**Parte 2**
* Aula prática
   * Implementação do exemplo do contador exemplificado para o _View Model_, mas agora utilizando _Live Data_

**Recursos**
* [Código da aula](https://github.com/isel-leic-pdm/PDM-1819-1-LI51D/commit/57b931a1e2d32da953b83280ebfaa8e526a054a3)
* [Lifecycle aware components](https://developer.android.com/topic/libraries/architecture/lifecycle)
* [View Model](https://developer.android.com/topic/libraries/architecture/viewmodel)
* [Live Data](https://developer.android.com/topic/libraries/architecture/livedata)

---

## <a name="aula-12">Aula 12 - Pedidos HTTP com a biblioteca Volley</a>
_25-10-2018 (15h30/18h30 - LH3)_

* Biblioteca Volley
 * Realização de pedidos HTTP
  * Biblioteca assíncrona
    * Pedido pode ser realizado na _UI thread_
    * _Callback_ que recebe a respsosta, executado na _UI thread_
  * Realização de pedidos utilizando `StringRequest`

**Recursos**
* [Código da aula](https://github.com/isel-leic-pdm/PDM-1819-1-LI51D/commit/505a679002254bca1acc50c49aa6fc2827180992)
* [Biblioteca Volley](https://developer.android.com/training/volley/)

---

## <a name="aula-13">Aula 13 - Aula Prática</a>
_26-10-2018 (15h30/18h30 - LS2)_

* Aula prática de apoio à realização da 1ª parte do trabalho prático

**Recursos**

* [Trabalho prático Parte 1](Docs/PDM-1819-1_Trab1.pdf)

---


