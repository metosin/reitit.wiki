```clj
(def Age
  [:and
   {:title "Age"
    :description "It's an age"}
   int? [:> 18]])

(m/properties Age)
;{:title "Age"
; :description "It's an age"} 

(m/form Age)
;[:and
; {:title "Age"
;  :description "It's an age"}
; int? [:> 18]]
```

```clj
(def OpenMap
  [:map
   [:x int?]
   [:y {:optional true} int?]
   [:z string?]])

(m/validate OpenMap {:x 1, :z "z", :EXTRA "key"})
; => true
```

```clj
int?

[:maybe keyword?]

[:vector int?]

[:tuple double? double?]

[:and int? [:> 18]]

[:map
 [:x int?]
 [:y int?]]
```

```clj
[type ?properties & children]

{:type type
 :properties ?properties
 :children children}
```

```clj
(def MultiSchema
  [:multi {:dispatch :type}
   [:sized [:map
            [:type keyword?]
            [:size int?]]]
   [:user [:map
           [:type keyword?]
           [:name string?]
           [:address {:optional true}
            [:map [:country keyword?]]]]]])

(m/validate MultiSchema {:type :sized, :size 10})
; => true

(m/validate MultiSchema {:type :user, :name "Tiina"})
; => true
```

```clj
(def MultiSchema
  [:multi {:dispatch 'first}
   [:sized [:tuple [:= :sized] [:map 
                                [:size int?]]]]
   [:user [:tuple [:= :user] [:map
                              [:name string?]
                              [:address {:optional true}
                               [:map [:country keyword?]]]]]]])

(m/validate MultiSchema [:sized {:size 10}])
; => true

(m/validate MultiSchema [:user {:name "Tiina"}])
; => true
```

```clj
(def MultiSchema
  [:multi {:dispatch 'first}
   [:sized [:tuple [:= :sized] [:map [:size int?]]]]
   [:user [:tuple [:= :user] [:map [:name string?]]]]])
```

```clj
(m/explain CompositeMap {:x -1, :y 2, :EXTRA true})
;{:schema ...,
; :value {:x -1, :y 2},
; :errors [{:path [1 1 1], :in [:x], :schema pos-int?, :value -1}
;          {:path [1], :in [:EXTRA], :schema ..., :type :malli.core/extra-key}
;          {:path [2], :in [], :schema ..., :value {:x -1, :y 2}}]}
```

```clj
(-> CompositeMap
    (m/explain {:x -1, :y -2, :EXTRA true}))

(m/explain CompositeMap {:x -1, :y -2, :EXTRA true})
;{:schema ...,
; :value {:x -1, :y -2, :EXTRA true},
; :errors [#Error{:path [1 2 1], :in [:x], :schema pos-int?, :value -1}
;          #Error{:path [1 3 1], :in [:y], :schema pos-int?, :value -2}
;          #Error{:path [1], :in [:EXTRA], :schema ..., :type :malli.core/extra-key}]}
```

```clj
(require '[malli.error :as me])

(-> CompositeMap
    (m/explain {:x -3, :y -2, :EXTRA true})
    (me/humanize))
;{:x ["should be positive int"]
; :y ["should be positive int"]
; :EXTRA ["disallowed key"]
; :malli/error ["x <= y"]}
```

```clj
(require '[malli.generator :as mg])

;; random
(mg/generate keyword?)
; => :?

;; using seed
(mg/generate [:enum "a" "b" "c"] {:seed 42})
;; => "a"

;; using seed and size
(mg/generate pos-int? {:seed 10, :size 100})
;; => 55740

;; regexs work too
(mg/generate 
  [:re #"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,63}$"] 
  {:seed 42, :size 10})
; => "CaR@MavCk70OHiX.yZ"

;; gen/elements (note, are not validated)
(mg/generate
  [:and {:gen/elements ["kikka" "kukka" "kakka"]} string?]
  {:seed 10})
; => "kikka"

;; portable gen/fmap
(mg/generate
  [:and {:gen/fmap '(partial str "kikka_")} string?]
  {:seed 10, :size 10})
;; => "kikka_WT3K0yax2"

(require '[clojure.test.check.generators :as gen])

;; gen/gen (note, not serializable)
(mg/generate
  [:sequential {:gen/gen (gen/list gen/neg-int)} int?]
  {:size 42, :seed 42})
; => (-37 -13 -13 -24 -20 -11 -34 -40 -22 0 -10)
```

```clj
(require '[malli.provider :as mp])

(def lie-mi
  {:type :restaurant
   :name "Lie Mi"
   :tags #{:street :vietnamese}
   :stars 4.3
   :address {:street "Hämeenkatu 14"
             :city "Tampere"}})

(def wanha-tappi
  {:type :restaurant
   :name "Wanha Tappi"
   :tags #{:burgers :beer}
   :address {:street "Jokipohjantie 18"
             :city "Tampere"}})

(mp/provide [lie-mi wanha-tappi])
;[:map
; [:type keyword?]
; [:name string?]
; [:tags [:set keyword?]]
; [:stars {:optional true} double?]
; [:address 
;  [:map 
;   [:street string?] 
;   [:city string?]]]]
```

```clj
(def Restaurant (mp/provide [lie-mi wanha-tappi]))

Restaurant
;[:map
; [:type keyword?]
; [:name string?]
; [:tags [:set keyword?]]
; [:stars {:optional true} double?]
; [:address
;  [:map
;   [:street string?]
;   [:city string?]]]]

(m/validate Restaurant lie-mi)
; => true

(m/validate Restaurant wanha-tappi)
; => true
```

```clj
(def Restaurant
  [:map
   [:type [:= :restaurant]]
   [:name string?]
   [:tags [:set keyword?]]
   [:stars [:and {:ui/type :rate} double?]]
   [:address
    [:map
     [:street string?]
     [:city string?]
     [:zip int?]]]])
```

```clj
(require '[malli.json-schema :as json-schema])

(json-schema/transform
  [:enum
   {:title "Fish"
    :description "It's a fish"
    :json-schema/type "string"
    :json-schema/default "perch"}
   "perch" "pike"])
;{:title "Fish"
; :description "It's a fish"
; :type "string"
; :default "perch"
; :enum ["perch" "pike"]}
```