REMINDER: TOW = Time of Writing

The stealth disadvantage to advantage feat uses the `:medium-armor-stealth` property
[`views.cljs`](https://github.com/Orcpub/orcpub/blob/ccb0f455792d0caae670d95b323cff10027a338b/src/cljs/orcpub/dnd/e5/views.cljs#L4609) `:medium-armor-stealth`

#### the var in views is assigned to a function in options (L3170@TOW)
[`options.cljc`](https://github.com/Orcpub/orcpub/blob/ccb0f455792d0caae670d95b323cff10027a338b/src/cljc/orcpub/dnd/e5/options.cljc#L3170) `:medium-armor-stealth [medium-armor-master-stealth]`

#### the function is defined a few thousand lines above the assignment (L1114 @ TOW)
[`options.cljs:L1114`](https://github.com/Orcpub/orcpub/blob/ccb0f455792d0caae670d95b323cff10027a338b/src/cljc/orcpub/dnd/e5/options.cljc#L1114)

```clojure
(def medium-armor-master-stealth
  (mods/fn-mod ?armor-stealth-disadvantage?
               (fn [armor]
                 (if (= :medium (:type armor))
                   true
                   (?armor-stealth-disadvantage? armor)))))
```

#### The boolean variable(?)/function `?armor-stealth-disadvantage?` is set or called from...
[`template_base.cljc:L49`](https://github.com/Orcpub/orcpub/blob/ccb0f455792d0caae670d95b323cff10027a338b/src/cljc/orcpub/dnd/e5/template_base.cljc#L49)

```clojure
?armor-stealth-disadvantage? (fn [armor]
                                   (:stealth-disadvantage? armor))
```
