## God sosies

### Deleted at FastDatePrinter:154

The deleted statement is an estimation. I guess that if you stimate with less acuracy there is no real harm... right?

    private void init() {
        final List<Rule> rulesList = parsePattern();
        mRules = rulesList.toArray(new Rule[rulesList.size()]);

        int len = 0;
        for (int i=mRules.length; --i >= 0; ) {
            len += mRules[i].estimateLength();
        }

        mMaxLengthEstimate = len; //DELETED
    }

Strength	5.0
Hits	12512
Test count	49
Assert count	170
Assert Hit total	855
Spoon type	CtOperatorAssignmentImpl
Type	replace
Total transplants	4

***

###Delete at ClassUtils:521

Very good sosie. The element deleted is not necesary

    public static boolean isAssignable(Class<?>[] classArray, Class<?>[] toClassArray, final boolean autoboxing) {
        if (ArrayUtils.isSameLength(classArray, toClassArray) == false) {
            return false;
        }
        if (classArray == null) {
            classArray = ArrayUtils.EMPTY_CLASS_ARRAY;
        }
        if (toClassArray == null) {
            toClassArray = ArrayUtils.EMPTY_CLASS_ARRAY; //DELETED
        }
        for (int i = 0; i < classArray.length; i++) {
            if (isAssignable(classArray[i], toClassArray[i], autoboxing) == false) {
                return false;
            }
        }
        return true;
    }

Strength	5.0
Hits	9
Test count	3
Assert count	33
Assert Hit total	33
Spoon type	CtAssignmentImpl
Type	delete
Total transplants	1
Nb of Var Diff	0
Nb of Call Diff	0
Messages	[]

***

### Delete at Range:433

A function returning a number that still abides to the expected properties

    public int hashCode() {
        int result = hashCode;
        if (hashCode == 0) {
            result = 17;
            result = 37 * result + getClass().hashCode();
            result = 37 * result + minimum.hashCode(); //DELETED
            result = 37 * result + maximum.hashCode();
            hashCode = result;
        }
        return result;
    }

Strength	5.0
Hits	5
Test count	1
Assert count	4
Assert Hit total	4
Spoon type	CtAssignmentImpl
Type	add
Total transplants	3
Nb of Var Diff	0
Nb of Call Diff	0
Messages	[]
Source	{
result = (37 * result) + (minimum.hashCode());
}

***

###Delete at StrTokenizer::859

It's not my problem situation. The delimMatcher is not used within StrTokenizer. Is only returned in a getDelim method so is problem of the caller to handle a possible null.

    public StrTokenizer setDelimiterMatcher(final StrMatcher delim) {
        if (delim == null) {
            this.delimMatcher = StrMatcher.noneMatcher(); //THIS ONE IS DELETED
        } else {
            this.delimMatcher = delim;
        }
        return this;
    }

Strength 10.0
Hits 1
Test count 1
Assert count 8
Assert Hit total 8
Spoon type CtAssignmentImpl
Type delete
Total transplants 1
Nb of Var Diff	0
Nb of Call Diff	0
Messages	[]
Source	{
this.delimMatcher = org.apache.commons.lang3.text.StrMatcher.noneMatcher();
}

***

### Delete at Range:458

This sosie invalidates a cache mechanism. 

    @Override
    public String toString() {
        String result = toString;
        if (result == null) {
            final StringBuilder buf = new StringBuilder(32);
            buf.append('[');
            buf.append(minimum);
            buf.append("..");
            buf.append(maximum);
            buf.append(']');
            result = buf.toString();
            //toString = result;
        }
        return result;
    }


Strength	5.0
Hits	5
Test count	2
Assert count	3
Assert Hit total	3
Spoon type	CtAssignmentImpl
Type	replace
Total transplants	3
Nb of Var Diff	0
Nb of Call Diff	0
Messages	[]
Source	{
toString = result;
}

***

### Delete at time.FormatCache: 252

        public int hashCode() {
            if(hashCode==0) {
                int rc= 0;
                for(final Object key : keys) {
                    if(key!=null) {
                        rc= rc*7 + key.hashCode();
                    }
                }
                hashCode= rc; //DELETED THIS
            }
            return hashCode;
        }

In this case the hash code is always 0. Forcing extreme collitions in maps and sets. Nothing more probably.

***

### Delete at FastDateParser:172

`currentFormatField= null; //DELETED`

Interesting sosie. Probably introducing memory leaks

Strength	5.0
Hits	15523
Test count	46
Assert count	160
Assert Hit total	15581
Spoon type	CtAssignmentImpl
Type	delete
Total transplants	3
Nb of Var Diff	0
Nb of Call Diff	0
Messages	[]
Source	{
currentFormatField = null;
}

***

### Delete statement at TypeUtils:907

The sosies acts on a method that return a map of the type arguments of a class in the context of another.

**Original:** If both classes are primitives it will return an empty map. 

**Sosie:** With the sosie a null is returned. 

**Classifications:** 

## Difficult to understand sosies

### Delete statement at ExtendMessageFormat:145

Is not easy to see what this sosie does and why it is working.

## Bad sosies

### Delete at StrBuilder:2425

If we had writen this one:
 `startIndex = (startIndex >= size ? size - 1 : startIndex);`

like this
 `if (startIndex >= size)startIndex = size - 1;`

coverage would revealed.

Strength: 5.0
Hits: 33
Test count: 4
Assert count: 44
Assert Hit total: 44
Spoon type: CtAssignmentImpl
Type: delete
Total transplants: 1
Nb of Var Diff	0
Nb of Call Diff	0
Source	{startIndex = startIndex >= (size) ? (size) - 1 : startIndex;}