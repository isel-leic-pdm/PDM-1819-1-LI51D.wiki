**Aulas**
* [Aula 01 (13-09-2018) - Apresentação](#aula-01)
* [Aula 02 (14-09-2018) - Aula prática](#aula-02)
* [Aula 03 (20-09-2018) - Aula prática](#aula-03)
* [Aula 04 (21-09-2018) - _Kotlin Tour_](#aula-04)
* [Aula 05 (27-09-2018) - _Kotlin Tour_](#aula-05)
* [Aula 06 (28-09-2018) - Ambiente de desenvolvimento](#aula-06)
* [Aula 07 (04-10-2018) - Activities - Introdução](#aula-07)


---

## <a name="aula-01">Aula 01 - Apresentação</a>
_13-09-2018 (14h00/15h30 - G.0.15)_

**Sumário**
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

---
**Recursos**
* [Kotlin language Home](https://kotlinlang.org/docs/reference/)
* [TPC 01](TPC#tpc-01)

---
## <a name="aula-03">Aula 03 - Aula prática</a>
_20-09-2018 (14h00/15h30 - G.0.15)_

* Aula prática. Resolução dos kotlin koans

---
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

---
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

---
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

---
**Recursos**
* [Android Studio Download](https://developer.android.com/studio/)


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

---
**Recursos**
* [Código da aula](https://github.com/isel-leic-pdm/PDM-1819-1-LI51D/commit/5c8362a8c4a495c1b8e7533f746a62d847c9e381)
* [Recursos em Android](https://developer.android.com/guide/topics/resources/providing-resources)
* [ConstraintLayout](https://developer.android.com/training/constraint-layout/)
* [Parcelable](https://developer.android.com/reference/android/os/Parcelable)


