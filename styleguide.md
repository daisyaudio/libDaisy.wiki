# Style Guide

## Overview

## Example files

### DaisySP module

Header:
```C
// # Markdown Title
// Description
//
// Details

#pragma once
#ifndef DSY_MODULENAME_H
#define DSY_MODULENAME_H

namespace daisysp
{

enum
{
    MODULENAME_STATE_A,
    MODULENAME_STATE_B,
    MODULENAME_LAST,
};

class modulename
{
    public:
    modulename () {}
    ~modulename () {}

    void init();

    float process(const float &in);

    inline void set_param(const float &param) { param_ = param; }

    void set_complex_param(const float &complex_param);

    private:

    float param_;
    float a_, b_;

};

} // namespace daisysp

#endif // DSY_MODULENAME_H

```

Implementation:
```C
#include <system_include.h>
#include "modulename.h"

using namespace daisysp;

void modulename::init()
{
    // Set private members to defaults
    param_ = 0.0f;
    a_ = 0.0f;
    b_ = 1.0f;
    // Do stuff
}

float modulename::process(const float &in)
{
    // Do something and return the output.
    return (in * param_) + a_ - b_;
}

void modulename::set_complex_param(const float &complex_param)
{
    a_ = complex_param;
    b_ = 1.0f - complex_param;
}

```

## general notes

### underscore separators

all function/variable names use underscores as a separator

### allman braces

We use allman style braces for both libraries.

```C
// So functions look like:
void do_something()
{
    foo = bar;
}

// instead of:
void do_something() {
    foo = bar;
}

```

this permits easier copy/paste when creating new modules, but also makes visual levels of indentation a little easier to see while working/reading code.

When used with if statements this also makes it very easy to comment out different logic statements, or even remove them for testing without having to worry about moving braces around.


