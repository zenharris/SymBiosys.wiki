I wondered if some session screen capture and code might amuse folks. Here is a typical user session using the ls command and explaining the Kernel code that generates it.

Shows how the resident assembler editor (rae) is integrated into the Command Line Interface. 

    .
    .g 9000
    Symbiosys Ver.IV
    Oct. MMX

    # date
    date 01-12-2010 19:31:59 est
    # ls commands*
    ls
    13-10-2010 23:59:24 2000 2264 31 :commands-vIV.experimental.rae
    20-10-2010 02:27:41 2000 22B6 3C :commands-vIV.I.rae
    14-11-2010 23:03:42 2000 230F 0F :commands-vIV.II.rae
    16-11-2010 01:13:52 2000 24D0 14 :commands-vIV.III.rae
    01-12-2010 19:28:21 2000 2506 15 :commands-vIV.IV.rae

    # rae
    rae
    2000-5FFF  1000-1FFC  0F00
    4506  17F1


      Given these defines into the kernel ....
    0330  zargc      .de $4f
    0340  zargv[0]   .de $50    for the command line argument
    0350  zargv[1]   .de $52

    0680  dir.prnt   .de $9025    print directory entry buffer
    0690  istr.prnt  .de $9028     for printing inline strings
    0720  proc.flist .de $9031     the batch file processor


    >pr 4600 5000
     4600  ;
     4601  !!!batchpr .md (execd.code)             and this macro ..
     4602             lda #l,execd.code
     4603             sta ivmp.addr
     4604             lda #h,execd.code
     4605             sta ivmp.addr+1
     4606             jmp call.flist
     4607             .me
     4608  ;
     4610  call.flist lda argc    and this common code to pick up the command line parameter
     4620             cmp #2
     4630             beq cfl.begin
     4640             jsr istr.prnt
     4650             .by 'fn' $00
     4660             rts
     4670  cfl.begin  zargcpy (zargv[1] pattern)     copies the arg to the pattern buffer
     4680             jmp proc.flist                          and call the kernel file list processor
     4690  ;

     then the actual code needed to make an ls command becomes


    this is the user supplied subroutine to be given to the batch processor to be executed  on every matching file, in the case of ls all it does is print the file details and returns

     4740  proc.ls    jsr dir.prnt           this is the kernel call to print the entry in the 
     4750             rts                                                   directory buffer
     4760  ;

    cmnd.ls is the calling point for the ls command

     4780  cmnd.ls    setosfl (readfrwrd)   sets the os to read the directory forward 
     4790             batchpr (proc.ls)    then the batch file list is called with a pointer to
     4800  ;                                      the code to be called when a match is encountered

