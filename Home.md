# Snippets

Code snippets that might be useful in connection with quelpa.

## Upgrade all packages once a week

This will call `quelpa-upgrade-all` after init if either the timestamp file
doesn't exist or the timestamp file's modification time is more than 7 days in
the past.

``` emacs-lisp
(defun my/quelpa-upgrade-all-maybe (&optional force)
  "Run `quelpa-upgrade-all' if at least 7 days passed since the last run.
The prefix FORCE will be passed to `quelpa-upgrade-all'."
  (interactive "P")
  (let ((timestamp (expand-file-name "last_upgrade" quelpa-dir))
        (days 7))
    (when (or (not (file-exists-p timestamp))
              (> (- (time-to-seconds) ; Current time - file modification time.
                    (time-to-seconds (nth 5 (file-attributes timestamp))))
                 (* 60 60 24 days)))
      (let ((current-prefix-arg force))
        (quelpa-upgrade-all))
      (write-region "" nil timestamp))))

(add-hook #'after-init-hook #'my/quelpa-upgrade-all-maybe)
```