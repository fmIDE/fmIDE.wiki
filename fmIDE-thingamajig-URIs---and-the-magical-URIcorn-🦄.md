**fmIDE thingamajig URIs** are a magical way to reference things in FileMaker databases.

Really!

Let's look at some:

This **thingamajig URI** references the Hello script in the fmguru.fmp12 database:

    fmguru&$script_name=Hello

and this 'points to' the 5th script step of the same script

    fmguru&$script_name=Hello&$script_step_number=5

This one also specifies exactly where the file is to be found:

    192.172.1.1/fmguru&$script_name=Hello&$script_step_number=5

This one also says to use Filemaker 19 (which can also have its uses!)

    fmp19/192.172.1.1/fmguru&$script_name=Hello&$script_step_number=5



**fmIDE thingamajig URIs**  are a short form of [fmIDE 'Name that thing' API][] fmp url, and are easily transformed into a magical fmp url link - with a little help of [the magical *fmIDE URIcorn* 🦄](#the-magical-fmide-thingamajig-uricorn-)

## So what are fmIDE thingamajig URIs exactly?

**fmIDE thingamajig URIs** are a short form of [fmIDE 'Name that thing' API fmp urls][fmIDE 'Name that thing' API fmp url].




    [[fmp/][server]/]file(&$var=value)*

At their shortest they are just a file name(*):

    fmguru

(*) Note: no fmp12 extension required!

This can be followed by any ([fmIDE 'Name that thing' API][fmIDE 'Name that thing' API fmp url]) variables to name the thing you want:


    fmguru&$custom_function_name=_Recalculate

You can even identify (*some*) things by number or id (or uuid - planned)


    fmguru&$base_table_name=Examples&field_id=12

Optionally you can specify the server address:

    192.172.1.1/fmguru&$script_name=Hello

…and the target FileMaker fmp protocol to use

    fmp19/192.172.1.1/fmguru&$script_name=Hello

Or just the fmp protocol:

    fmp19//fmguru&$script_name=Hello

Note:
- If no server address is specified, then the file must already be open! 
- *unless*, of course, the magical URIcorn 🦄 knows where your server is…

## The magical fmIDE thingamajig URIcorn 🦄

The fmIDE URIcorn 🦄 is the magical beast that, when presented with an fmIDE thingamajig URI, takes you there in the blink of an eye! 🪄

She looks like this `[🦄]`or maybe like this `[🦄→![fmIDE Logo][FIXME]]` and her magic works like this:

She first consumes a **thingamajig URI** like this one:

    fmguru&$script_name=Hello

and applies to it what default knowledge she has of your environment:

    fmp19/192.172.1.1/fmguru&$script_name=Hello

[If she knows nothing about you, she'll assume `fmp/$/`]

This she pads out to a full blown [fmIDE 'Name that thing' API fmp url][]:

    fmp19://192.172.1.1/fmguru?script=fmIDE&$script_name=Hello

…and, with a swish of her magic URIhorn 🦄, she calls fmIDE and 'names that thing', and lets the magic of fmIDE unfold…

✨

…voilà, you are transported exactly to that place! (She really is magic!)

## 


## Hey, but what is this 'thingamajig' word, anyhow?

[Wikipedia](https://en.wiktionary.org/wiki/thingamajig) says:

> **Thingamajig**
>
> *Noun*
> **thingamajig** (plural [thingamajigs](https://en.wiktionary.org/wiki/thingamajigs#English))
>
> 1. ([informal](https://en.wiktionary.org/wiki/Appendix:Glossary#informal)) Something that one does not know the name of.
>
>    - *He used this, this... this **thingamajig** you saw him with the other day to fix the problem.*

So, let's go fix some problems with some **fmIDE thingamajig URIs**!

---
[fmIDE 'Name that thing' API fmp url]:fmIDE-'Name-that-thing'-fmp-url
[fmIDE 'Name that thing' API fmp url]:fmIDE-'Name-that-thing'-fmp-url
[fmIDE 'Name that thing' API fmp url]:fmIDE-'Name-that-thing'-fmp-url