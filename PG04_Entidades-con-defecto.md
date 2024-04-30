En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|   Internal duplication  |     subsistema      |   tests\com\chess\tests          |   [57-737](https://github.com/amir650/BlackWidow-Chess/tree/master/tests/com/chess/tests)              | N/A   |Incode    |
|   External duplication        |  subsistema         |   tests\com\chess\tests          |     [646](https://github.com/amir650/BlackWidow-Chess/tree/master/tests/com/chess/tests)     |      N/A      |       Incode                             |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|      Comments      |    Métodos       |       [calculateBishopLegals](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java )      |     986 -1066     |     N/A| PMD                   |
|     long code length       |     Clase      |        src\com\chess\engine\bitboards |     [8-…]( https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java)    |             N/A          |       Incode , PMD              |
|  long parameter list          |      Clase |    src\com\chess\engine\classic\board |   [427-435]( https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)       | NP  |          incode                | 
|  long parameter list          | Clase          |       src\com\chess\engine\classic\board |    [459-467](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)     |  NP    |       incode                 | 
|  long parameter list          |      Clase     |    src\com\chess\engine\classic\board        |   [364-374](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)     | NP |            incode                  | 
| exceso de comentarios | clase | [com.chess.engine.bitboards.chessBitSet.java](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/ChessBitSet.java) | line 4-38 | Visto en codigo | PMD |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|God Class|Clase|[PGNUtilities](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/pgn/PGNUtilities.java)             | Conjunto completo de la clase          |WMC ATFD TCC                  |PMD
| Speculative Generality | Clase       |  src.com.chess.engine.classic.player.ai.RookStructureAnalyzer.java         | [Toda la clase](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/player/ai/RookStructureAnalyzer.java)        |   SIX, DIT   |     Inspección manual                 |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Duplicación**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Duplicated Code| Método | [Piece](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java)| 590 - 837|VG LC | InCode y PMD                   |                     |
| Duplicated Code (1) |  Clase | src.com.chess.engine.classic.pieces.Bishop.java   | [40 - 83](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Bishop.java)         |          VG, LC              |    PMD, Incode                 |
| Duplicated Code (1) |  Clase | src.com.chess.engine.classic.pieces.Queen.java    | [39 - 82](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Queen.java)         |      VG, LC                   |        PMD, Incode             |
| Duplicated Code (1) |  Clase | src.com.chess.engine.classic.pieces.Rook.java     | [37 - 80](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/pieces/Rook.java)         |       VG, LC                 |        PMD, Incode              |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|         |          |             |          |                        |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|  Data Class          | Clase          |      [Row](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/gui/GameHistoryPanel.java)       | 76 - 100         | WMC LCOM NOA                    |PMD                    |
|Data Clump            | Método          |[Move](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)             |427-435          |NP                         |InCode                    |
| Data Class | Clase   |  src.com.chess.engine.classic.board.MoveTransition.java | [5](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/MoveTransition.java) | WMC, LCOM, NOA  | PMD, Incode |
| dataclass | clase | [com.chess.engine.classic.board.MoveTransition](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/MoveTransition.java) | line 5 | WMC, LCOM y NOA | PMD |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Tradition Breaker           |Clase           |[Move](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)             |287-294          |N/A                        |InCode                    |
|Inappropriate Intimacy|Clase|com.chess.engine.bitboards.bitboard.java|[Clase entera](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java)|LCOM|SourceMeter, Inspección manual|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Message Chains|Clase|com.chess.engine.classic.board.boardUtils|[93-122](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/BoardUtils.java)|CBO, RPC|          PMD          |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
