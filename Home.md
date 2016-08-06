ieee 754 portability routines

IEEE 754 is the standard for floating point arithmetic.
However it is not supported by every machine, and it doesn't specify a standard for byte endianness or even, as far as I'm aware, the internal layout of the bits in the number. So as a result ANSI C and many other languages specify that floating-point arithmetic is "implentation-defined". 
This has two practical results. The first is that mathematical routines may yield slightly different (or very different if not written stably) outcomes on different devices. There's not much anyone can do about that except perform all calculations in emulation. The second is that the code 

    double real = PI;
    FILE *fp;

    fwrite(&real, sizeof(double), 1 fp);

    /* on another machine */

    fread(&real, sizeof(double), 1, fp);

won't work reliably.

So I have written four routines

    double freadieee754(FILE *fp, int bigendian);
    float freadieee754f(FILE *fp, int bigendian);
    int fwriteieee754(double x, FILE *fp, int bigendian);
    int fwriteieee754f(float x, FILE *fp, int bigendian);

They should be used for reading and writing IEEE floating point numbers to binary files,
whenever it is important that code be portable and not dependent on the particular 
representation for "double" or "float" the machine happens to have.






