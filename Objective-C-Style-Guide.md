Positioning of Symbols
===

In general, the following rules advocate for using either zero or one spaces between certain elements of the language. Other than indentation, multiple consecutive spaces are not allowed.

Asterisk
---
Asterisks must always be preceded by one space.

	Type *object;
	- (Type *)object;
	- (void)method:(Type *)object;
	Type *object = (Type *)casting; 
	
Method Headers
---
	
Method headers must have one space between the class/instance symbol and the return type. 

Return types and parameter types must have no trailing or leading space. 

There must be no space between the return type and the beginning of the method name. There must be no space around colons. There must be no space between parameter name and parameter type. 

Only one space or a newline plus appropriate tabbing to line up colons shall follow each parameter.

	- (return_type)method;
	- (return_type)method:(id)arg;
	
	- (return_type)method:(id)arg more:(id)arg;
	
	- (return_type)method:(id)arg
					  more:(id)arg;

Operators
---

All binary operators are preceded and followed by one space.

	variable = value;
	variable += value;
	[indexPath row] == 0
	variable < value
	condition && condition
	
All unary operators shall be attached to their operand.
	
	variable++;
	variable--;
	--variable;
	!value
	-value

Significantly long operations may be split into multiple lines, where the operator must lead the line. Prefer to split longer operations up until multiple operations and assignments.

	value 
	+ otherValue
	
	if (condition
	|| otherCondition)
	
Curly Brackets
---

Method definitions shall have their opening bracket on the next line.

	- (void)method
	{
	
	}

All other curly-bracketed statements shall start on the same line.

	typedef enum {
	
	};
	
	if (condition ) {
	}
	
	switch(value) {
	}

All conditionals must have curly brackets, thus the following is not acceptable:

	if (condition)
		statement;

Message Sending
---

There shall be no space between an opening bracket and its receiver, nor should there be space between the closing bracket and the method name or last argument. 

There must be one space between the receiver and the first label and one space between labels and the preceding argument. Messages may be split up between lines and the colons must be aligned.

	[receiver message];
	[receiver message:argument];
	[receiver message:argument other:argument];
	[receiver message:argument
				other:argument];


Indentation and Spacing
---

Indentation shall be four spaces wide. 

Method headers shall not have any indentation. 

Any form of a bracket followed by a new line must increase indentation by exactly four spaces.

	- (void)method 
	{
		if (condition) {
			if(condition) {
				statement;
			}			
		}
	}

Property declarations shall not be indented and shall contain exactly one space between each element.

	@property (nonatomic, strong) IBOutlet UIView *view;

Variable declaration and assignment shall begin at the current indentation of the method and there shall be exactly on space between each element.

	Type *name = value;
		
Types with protocol decorators must have one space between them:

	id <Protocol> variable;
	- (id <Protocol>)method;
	- (void)method:(id <Protocol>)param;
			

Keyword Statements
---

Keyword statements must contain one space between it and its following token and must be succeeded by a single space before its opening bracket.

	if (statement) {
	}

New lines within bracketed statements
---

A bracketed statement's contents must begin immediately on the first line succeeding the bracket and end on the line preceding the closing bracket. In other words, no extra leading or trailing newlines inside a bracketed statement.

	- (void)method 
	{
		id var;		
		if (condition) {
			statement;
			statement;
			statement;
		}
		
		[self method];
	}
	
	
	
All bracketed statements must be followed by a newline after its closing bracket.

	- (void)method
	{
		if (condition) {
			statement;
		}
	
		statement;
	}
	
	- (void)method
	{
	
	}
	
One newline should be inserted between chunks of code within a bracketed statement to logically break up behavior. No more than one newline may be inserted between any two lines of code.

	- (void)method
	{
		statementRelatingToThing1;
		statementRelatingToThing1;
		
		statementRelatingToThing2;
		statementRelatingtoThing2;
	}


Ordering Structure
===

Class Interfaces
---

The following order shall be used in interface files. Newlines must separate each area.

	1. Import statements
	2. Forward declarations
	3. Constant variable declarations and C functions
	4. Type definitions, enumerations
	5. Protocol definitions
	6. Class interface

Within a class interface, the following order should be preserved, with new lines between each area and a newline succeeding the @interface and preceding @end.

	1. Class methods
	2. Initializers
	3. Properties
	4. Other instance methods
	
Here is an example of the previous rules:

	#import <Framework/Header.h>
	@import Framework;
	
	@class Type;
	
	extern Type *const Variable;
	extern Type *Func();
	
	typedef enum {
		TypeValue
	} Type;

	@protocol Protocol <Proto>

	- (void)method;

	@end
	
	@interface Type : Type <Protocol>
	
	+ (instancetype)classMethod;
	
	- (instancetype)init;
	
	@property (nonatomic, strong) Type *variable;
	
	- (void)instanceMethod;
	
	@end


Class Implementations
---

The following order should be used in implementation files. Newlines must separate each area.
	
	1. Import statements
	2. Constant variable declarations and C functions
	3. Type definitions, enumerations
	4. Private class interface (shall follow the same order as 9b.)
	5. Class implementation
	
The order within the implementation is too vast to properly list out, nor would it make sense for all classes to follow the same scheme. In general, methods should be grouped together when they are of similar nature. Methods from the same protocol, initializers, class methods, lifecycle methods, etc. are examples of similar natured methods.

Other Orders
---

Interfaces that contain IBOutlet properties should group those properties together as a separate group from other properties, above all other properties.

	@interface Type : Type ()
	
	@property IBOutlet Type *t;
	@property IBOutlet Type *t;
	
	@property Type *t;
	@property Type *t;
	
	@end
	
Style
===

Method Naming
---

In general, the name of methods should be derived from the perspective of how they are used, not how they are implemented. 

Methods should read like pseudo-sentences using nouns, verbs and prepositions to describe their goal. The guidelines on nouns, verbs and prepositions are as follows:

Prepositions
---

Prepositions are words like **with**, **for**, **at** and **from**. A preposition describes the relationship between a parameter and the message receiver - either the relationship that will be established by the method or a relationship that currently exists. Thus, prepositions are only used in methods that have parameters.

When a preposition appears in the method, the preposition not only describes the relationship between the receiver and the following parameter, but also subsequent parameters in the method. That is, a method like the following indicates that the preposition 'With' describes the relationship with both the type and the length parameters.

	- (instancetype)initWithType:(Type *)type length:(int)length;
	
Because this 'carry through' of prepositions is assumed, a preposition should only be explicitly written once per method. In other words, the following is not allowed because the 'with' in front of 'Length' is implicitly assumed:

	- (instancetype)initWithType:(Type *)type withLength:(int)length;
	
Methods may have multiple prepositions; the following example the Schema is prepositioned by 'With' and the URL is prepositioned by 'at'.
	
	- (instancetype)initWithSchema:(Schema *)schema atURL:(NSURL *)url;
	
Methods with multiple prepositions also follow the 'carry through' rule of prepositions, where the nearest explicit preposition is applied to a parameter. In this example, Schema is prepositioned by 'With' while both host and path are prepositioned by 'at'.

	- (instancetype)initWithSchema:(Schema *)schema atHost:(NSString *)host path:(NSString *)path;

Prepositions should be used in accordance with English grammar. There are a few common prepositions you will often see: with, for, at and from. 

The preposition 'with' is used when the receiver will become the parent of the parameter value in the object graph or the receiver will consume the parameter value directly in the execution the method. Initializers and pure functions often use 'with'.
	
	- (instancetype)initWithValue:(Type *)value;

The preposition 'for' is used when the receiver is the root of some object graph and the parameter qualified by 'for' will qualify the part of that subgraph being accessed.

	- (void)insertValue:(Type *)value forSectionKey:(id)key;
	- (id)valueForSectionKey:(id)key;

The preposition 'from' is used when the parameter value will be the source for some operation; thus, the method could be transforming the parameter value into another type or accessing information deeper within the parameter value.

	- (Type *)readFromConnection:(Connection *)connection;
	- (CGPoint)convertPoint:(CGPoint)point fromView:(UIView *)view;
	- (Type *)valueFromDictionary:(NSDictionary *)dictionary;

The preposition 'at' is used to indicate the parameter is a location (space or time). Indices into arrays, filesystem paths, URLs of all kinds are all locations.
	
	- (id)objectAtIndex:(NSUInteger)index;

Setter methods do not require a preposition to qualify the parameter; it is assumed that a setter method named setName: is implicitly defined as:

	- (void)setNameWithString:(NSString *)name;
	
but this would be redundant, so simply setName: is used.

Nouns
---

Nouns are used to describe the type or name (with respect to the receiver) of a parameter or return value. 

The word preceding a parameter in a method label is usually always a noun (but in some circumstances can be an adjective). The first word of a method that has a return value is usually always a noun (but in some circumstances can be a verb).

The following method uses two nouns - title and state - to describe the parameters with respect to how the receiver will view them. Both nouns immediately precede their associated parameter.

	- (void)setTitle:(NSString *)title forState:(UIControlState)controlState;

Parameter nouns may also be the type of the parameter if there is no appropriate name for the noun.

	- (instancetype)initWithData:(NSData *)data;
	- (instancetype)initWithString:(NSString *)string;


Nouns are often the word immediately preceding a parameter in a method label or the first word in a method that returns a value. 






State methods use no verbs or the verbs 'set', 'add' or 'remove'.

Behavior methods must always use a verb

Accessor methods: Standard getters and setters per the Objective-C style guide. 

Setters may carry extra parameters when the new value must be qualified in some way; e.g. change the value with animation or change the value for a specific part of the object's subgraph. 

	[object setValue:value animated:YES];


Use the 'with' preposition when the receiver will become the parent of the parameter in the object graph or the receiver will directly use the information in the parameter. Most initializers will use 'with'; many pure functions will use 'with'. For example, the following message will create an object graph where the array is the parent to the objects in the array:

	[NSArray arrayWithObjects:a, b, c, nil];

Use the 'for' preposition when the parameter is accessing a portion of the subgraph rooted at the receiver. For example, the following method indicates that request (receiver) has a child object that represents HTTP headers and this method will select the specific element in that subgraph.

	[request valueForHTTPHeaderField:field];

Use the 'from' preposition when the parameter is to be considered a source object that the receiver will extract data from (including methods that perform a transformation of the 'source' to produce a transformed value) or describing a from/to transition.

	[session uploadTaskFromRequest:request fromFile:fileSource];
	[view convertPoint:point fromView:view]
	[object transitionFromObject:o toObject:o];

Use 'at' when specifying a location; whether an index in an array, a location in memory or a path on the filesystem.
	
	[array objectAtIndex:index];
	[fileManager contentsAtPath:path];
	
	
Event methods

getters that return multiple values through references 

Variable Naming
---

Storage decorators will precede the type.

	__weak Type *name;


Constant Naming
---

Protocol Method Naming
---



Architecture and Flow
===

View Controller Specific
---
