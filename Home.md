# sparqling-mode

Emacs major mode for SPARQL

Add .emacs
```elisp
(autoload 'sparqling-mode "sparqling-mode" "Major mode for SPARQL" t)
(add-to-list 'auto-mode-alist '("\\.rq\\'" . sparqling-mode))
```
