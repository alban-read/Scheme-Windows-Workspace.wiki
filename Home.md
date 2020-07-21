## Welcome to the Scheme-Windows-Workspace 

I have a windows workspace application that I have used for years; and at some point I changed it to use 
Chez Scheme rather than JavaScript as its script engine. 

I find Chez Scheme is great for binding to C libraries and for automation.

This project just concentrates on the interactive workspace itself.

## Latest release

Towards the end of July; I took a couple of days off; spent the long weekend revitalising some of my old Scheme and C++ code.

Trimming out a lot of not very interesting library code; reducing the workspace back to its essential features; tidying up a bit was fairly boring. I did manage to simplify things considerably which is always good.

I was pleased to figure out how to interrupt long running Scheme processes without crashing everything; and added a time field to the status bar; little things I meant to do but never got around too.

I have got the escape key simulating control-c now.

Having done that I just added in some fun things.

In a separate FORTH project I am looking to create a moon-bugs game; I have been using GDI plus for the graphics.

Since the Scheme Workspace also has an image viewer I looked into doing some animation with that; I found the workspace image-viewer unsurprisingly was too slow; it was just designed for viewing graphs; so I sped it up a bit.

To speed it up I added triple buffering; a fast draw path; some timers to re-display the screen and an event to call the game loop.

Now all you need to do is; supply the game loop and tell the workspace how often to call it you also tell the image how often to re-display itself.

Your loop just needs to swap buffers when it has finished updating and drawing.

To test this I animated some translucent circles; which are of course very simple.



```Scheme
;; Simple animation in image view
;; using the two timers

(clr 800 600)

(define circlecount 1000)

;; make a new circle
(define newcircle
  (lambda ()
    (list
      (list (random 800) (random 600))
      (list (- 5 (random 10)) (- 5 (random 10)))
      (list (random 255) (random 255) (random 255)))))

;; make n new circles
(define newcircles 
  (lambda (n) 
	(let ([l '()])
	  (dotimes n 
		(set! l (append l (list (newcircle))))) l)))

;; keep a list of circles
(define circles 
  (newcircles circlecount))

;; unjam any circle that is stuck	
(define unstickv 
 (lambda (v) 
	(list (if (= (car v) 0) (- 5 (random 10)) (car v))
		  (if (= (cadr v) 0) (- 5 (random 10)) (cadr v))))) 

(define count-offscreen
 (lambda ()
	(let ([count 0])
	 (for e in circles 
	  (when 
		(or 
		 (> (caar e) 800) 
		 (< (caar e) 0)
		 (> (cadar e) 600) 
		 (< (cadar e) 0))
			(set! count (+ count 1))))  count ))) 
			
(define all-off 
	(lambda ()
	 (>= (count-offscreen) circlecount)))



;; move all circles
(define move-circles
 (lambda (c)
 (list (map + (car c)(cadr c)) (unstickv (cadr c)) (caddr c))))

;; draw a circle
(define drawcirc
 (lambda (c) 
	(apply fill (append (caddr c) (list 128)))
	(apply colour (append (caddr c) (list 255)))
	(pen-width 1.5)
    (apply fill-ellipse (append (car c) (list 50 50)))
	(apply draw-ellipse (append (car c) (list 50 50)))))

;; perform one step
(define circle-step
 (lambda ()
	(fill 0 0 0 255)
	(fill-rect 0 0 800 600)
	(map drawcirc circles)
	(gswap 0)
	(when (all-off) 
		(set! circles 
			(newcircles circlecount)))
	(set! circles (map move-circles circles))))

(define every_step 
	(lambda ()
		(circle-step)(gc)))

;; timer refresh
(set-repaint-timer 30)

;; run every animation step on the timer
(set-every-timer 1000 60)


```
I think using the two timers; makes life a lot less tedious when it comes to animation.

It is a very simple test; but it runs smoothly; and consistently; which it didn't do before.

It strikes me that a similarity between FORTH and Scheme is that neither have a lot of named variables; relative I mean to C.

You can have lists and traverse their structure instead of naming every little thing.

![circles](https://github.com/alban-read/Scheme-Windows-Workspace/blob/master/assets/Circles.PNG)
