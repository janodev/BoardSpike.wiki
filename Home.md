![Sprint 13](https://github.com/janodev/BoardSpike/raw/master/Wiki/sprint13.png)

- Weird misalignment there 👆
- bug: if I expand and then rotate three times, scroll doesn’t work until I expand and collapse, 
  suggesting parent.view.isUserInteractionEnabled = false may still be in effect (or something)
- bug: when adding a new column, then rotating, the new column has the wrong width.