# Drafts

```clj
(defaction welcome-email “send welcome email to :name” 
   [state {:keys [name] :as params}]
   (let [response (mailer/send name)]
     (if (:ok? response)
         “done”
          (format “nope, see why: %s” (:message response)))

(bot/register 
  welcome-email)

(bot/start!)
```