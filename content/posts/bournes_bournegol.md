+++
title = "Bourne's bournegol"
date = 2023-01-15T09:00:00-07:00
draft = false
tags = ['dustin']
+++

When I was first learning the C language, I was fascinated by the preprocessor, as many new C developers are. The macro system felt like a way to carve your own language. It is deceptively simple too. Many developers praise the macro systems found in Lisp, Rust, Nim, etc., and rightly so. Those macros correct the type safety, structural and hygiene issues of simple C preprocessor macros, but they do that with added complexity. Abusing the C preprocessor is a pastime with a long, decorated history. Recent projects like [interface99](https://github.com/hirrolot/interface99) attempt to add entire features to C, such as interfaces. There's also the impressive [Cello project](https://libcello.org). One of the earliest examples of C macro shenanigans I discovered was `bournegol`. It was so silly, yet it was used to build the Version 7 Unix shell (`sh`) and the `adb` debugger.

While pursuing his PhD in dynamical astronomy, Stephen Richard Bourne worked on an ALGOL 68 compiler. He and Michael Guy built ALGOL 68C, which they used to program CAMAL. In late 1975, Stephen wrote the first versions of V7 `sh` and `adb`. According to Russ Cox, Stephen was more at home in ALGOL but wrote the tools in C, so to make the programming environment more comfortable, he wrote a macro system called `bournegol`.

Here's a sample of what `bournegol` looks like, taken from [this page on bournegol](https://oldhome.schmorp.de/marc/bournegol.html):

```c
IF a1
THEN	BOOL	clear;
    IF (clear=digit(*a1))==0
    THEN	++com;
    FI
    WHILE *++com
    DO INT	i;
       IF (i=stoi(*com))>=MAXTRAP ORF i<MINTRAP
       THEN	failed(*com,badtrap);
       ELIF clear
       THEN	clrsig(i);
       ELSE	replace(&trapcom[i],a1);
        IF *a1
        THEN	getsig(i);
        ELSE	ignsig(i);
        FI
       FI
    OD
ELSE	/* print out current traps */
    INT		i;

    FOR i=0; i<MAXTRAP; i++
    DO IF trapcom[i]
       THEN	prn(i); prs(colon); prs(trapcom[i]); newline();
       FI
    OD
FI
```

As you can see, this is a wholly unnecessary cosmetic change to C, but it led to the development of tools we all use implicitly or explicitly every day. A craftsman takes his tools and bends them to his needs. The downside of a bespoke language like this is that other people may not enjoy it, may find it harder to read and may not even bother. I believe it's important to support the desire to craft and make your tools yours. I bet Stephen had a great time devising these macros and then putting them to use. I felt the same joy when I wrote a macro renaming `while` to `loop`; it immediately made the language feel like my own, which increased my interest in learning it. Do I think we should all be writing bespoke macros? Hell no, I don't want to deal with your creative expression, but perhaps our languages can permit personal creativity and the crafting of tools while keeping the result bearable for others to use. I think Lisp was a small step in the right direction, and languages like Nim and Rust strike that balance much better.

If you want to program in `bournegol`, then add this to your C project and have fun :).

```c
/*
 *	UNIX shell
 *
 *	S. R. Bourne
 *	Bell Telephone Laboratories
 *
 */

#define LOCAL	static
#define PROC	extern
#define TYPE	typedef
#define STRUCT	TYPE struct
#define UNION	TYPE union
#define REG	register

#define IF	if(
#define THEN	){
#define ELSE	} else {
#define ELIF	} else if (
#define FI	;}

#define BEGIN	{
#define END	}
#define SWITCH	switch(
#define IN	){
#define ENDSW	}
#define FOR	for(
#define WHILE	while(
#define DO	){
#define OD	;}
#define REP	do_lbr
#define PER	}while(
#define DONE	);
#define LOOP	for(;;){
#define POOL	}


#define SKIP	;
#define DIV	/
#define REM	%
#define NEQ	^
#define ANDF	&&
#define ORF	||

#define TRUE	(-1)
#define FALSE	0
#define LOBYTE	0377
#define STRIP	0177
#define QUOTE	0200

#define EOF	0
#define NL	'\n'
#define SP	' '
#define LQ	'`'
#define RQ	'\''
#define MINUS	'-'
#define COLON	':'

#define MAX(a,b)	((a)>(b)?(a):(b))
```
