> Talk is cheap. Show me the code. --- Linus Torvalds

In this page, we will delve into code. It focuses on the basic design principles/choices underlying the code. It mainly serves as a *private* memo. You can safely skip it, without missing anything important about `Chameleon`.

# Classes Design

## The Site Related Classes

![site-class-hierarchy](https://github.com/hengxin/chameleon-transactional-kvstore/blob/2pc/src/main/resources/doc/class%20diagram.png)

## The RVSI Specification Related Classes

RVSI specification related classes are in the package [`client.clientlibrary.rvsi`]().

![rvsi-uml-class](https://github.com/hengxin/chameleon-transactional-kvstore/blob/2pc/src/main/resources/doc/rvsi-uml-class.png)

### Subpackage [`rvsispec`]()

### Subpackage [`vc`]()

