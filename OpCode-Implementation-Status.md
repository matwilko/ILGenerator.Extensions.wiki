| Emit OpCode    | IL Opcode      | Implemented |
-----------------|----------------|:-----------:|
| Nop            | nop            |      Y      |
| Break          | break          |      Y      |
| Ldarg_0        | ldarg.0        |      Y      |
| Ldarg_1        | ldarg.1        |      Y      |
| Ldarg_2        | ldarg.2        |      Y      |
| Ldarg_3        | ldarg.3        |      Y      |
| Ldloc_0        | ldloc.0        |      Y      |
| Ldloc_1        | ldloc.1        |      Y      |
| Ldloc_2        | ldloc.2        |      Y      |
| Ldloc_3        | ldloc.3        |      Y      |
| Stloc_0        | stloc.0        |      Y      |
| Stloc_1        | stloc.1        |      Y      |
| Stloc_2        | stloc.2        |      Y      |
| Stloc_3        | stloc.3        |      Y      |
| Ldarg_S        | ldarg.s        |      Y      |
| Ldarga_S       | ldarga.s       |      Y      |
| Starg_S        | starg.s        |      Y      |
| Ldloc_S        | ldloc.s        |      Y      |
| Ldloca_S       | ldloca.s       |      Y      |
| Stloc_S        | stloc.s        |      Y      |
| Ldnull         | ldnull         |      Y      |
| Ldc_I4_M1      | ldc.i4.m1      |      Y      |
| Ldc_I4_0       | ldc.i4.0       |      Y      |
| Ldc_I4_1       | ldc.i4.1       |      Y      |
| Ldc_I4_2       | ldc.i4.2       |      Y      |
| Ldc_I4_3       | ldc.i4.3       |      Y      |
| Ldc_I4_4       | ldc.i4.4       |      Y      |
| Ldc_I4_5       | ldc.i4.5       |      Y      |
| Ldc_I4_6       | ldc.i4.6       |      Y      |
| Ldc_I4_7       | ldc.i4.7       |      Y      |
| Ldc_I4_8       | ldc.i4.8       |      Y      |
| Ldc_I4_S       | ldc.i4.s       |      Y      |
| Ldc_I4         | ldc.i4         |      Y      |
| Ldc_I8         | ldc.i8         |      Y      |
| Ldc_R4         | ldc.r4         |      Y      |
| Ldc_R8         | ldc.r8         |      Y      |
| Dup            | dup            |      Y      |
| Pop            | pop            |      Y      |
| Jmp            | jmp            |      Y      |
| Call           | call           |      Y      |
| Calli          | calli          | No - won't support, use EmitCalli, as per documentation advise |
| Ret            | ret            |      Y      |
| Br_S           | br.s           |      Y      |
| Brfalse_S      | brfalse.s      |      Y      |
| Brtrue_S       | brtrue.s       |      Y      |
| Beq_S          | beq.s          |      Y      |
| Bge_S          | bge.s          |      Y      |
| Bgt_S          | bgt.s          |      Y      |
| Ble_S          | ble.s          |      Y      |
| Blt_S          | blt.s          |      Y      |
| Bne_Un_S       | bne.un.s       |      Y      |
| Bge_Un_S       | bge.un.s       |      Y      |
| Bgt_Un_S       | bgt.un.s       |      Y      |
| Ble_Un_S       | ble.un.s       |      Y      |
| Blt_Un_S       | blt.un.s       |      Y      |
| Br             | br             |      Y      |
| Brfalse        | brfalse        |      Y      |
| Brtrue         | brtrue         |      Y      |
| Beq            | beq            |      Y      |
| Bge            | bge            |      Y      |
| Bgt            | bgt            |      Y      |
| Ble            | ble            |      Y      |
| Blt            | blt            |      Y      |
| Bne_Un         | bne.un         |      Y      |
| Bge_Un         | bge.un         |      Y      |
| Bgt_Un         | bgt.un         |      Y      |
| Ble_Un         | ble.un         |      Y      |
| Blt_Un         | blt.un         |      Y      |
| Switch         | switch         |      Y      |
| Ldind_I1       | ldind.i1       |             |
| Ldind_U1       | ldind.u1       |             |
| Ldind_I2       | ldind.i2       |             |
| Ldind_U2       | ldind.u2       |             |
| Ldind_I4       | ldind.i4       |             |
| Ldind_U4       | ldind.u4       |             |
| Ldind_I8       | ldind.i8       |             |
| Ldind_I        | ldind.i        |             |
| Ldind_R4       | ldind.r4       |             |
| Ldind_R8       | ldind.r8       |             |
| Ldind_Ref      | ldind.ref      |             |
| Stind_Ref      | stind.ref      |             |
| Stind_I1       | stind.i1       |             |
| Stind_I2       | stind.i2       |             |
| Stind_I4       | stind.i4       |             |
| Stind_I8       | stind.i8       |             |
| Stind_R4       | stind.r4       |             |
| Stind_R8       | stind.r8       |             |
| Add            | add            |      Y      |
| Sub            | sub            |      Y      |
| Mul            | mul            |      Y      |
| Div            | div            |      Y      |
| Div_Un         | div.un         |      Y      |
| Rem            | rem            |      Y      |
| Rem_Un         | rem.un         |      Y      |
| And            | and            |      Y      |
| Or             | or             |      Y      |
| Xor            | xor            |      Y      |
| Shl            | shl            |      Y      |
| Shr            | shr            |      Y      |
| Shr_Un         | shr.un         |      Y      |
| Neg            | neg            |      Y      |
| Not            | not            |      Y      |
| Conv_I1        | conv.i1        |      Y      |
| Conv_I2        | conv.i2        |      Y      |
| Conv_I4        | conv.i4        |      Y      |
| Conv_I8        | conv.i8        |      Y      |
| Conv_R4        | conv.r4        |      Y      |
| Conv_R8        | conv.r8        |      Y      |
| Conv_U4        | conv.u4        |      Y      |
| Conv_U8        | conv.u8        |      Y      |
| Callvirt       | callvirt       |      Y      |
| Cpobj          | cpobj          |      Y      |
| Ldobj          | ldobj          |      Y      |
| Ldstr          | ldstr          |      Y      |
| Newobj         | newobj         |      Y      |
| Castclass      | castclass      |      Y      |
| Isinst         | isinst         |      Y      |
| Conv_R_Un      | conv.r.un      |      Y      |
| Unbox          | unbox          |      Y      |
| Throw          | throw          |      Y      |
| Ldfld          | ldfld          |             |
| Ldflda         | ldflda         |             |
| Stfld          | stfld          |             |
| Ldsfld         | ldsfld         |             |
| Ldsflda        | ldsflda        |             |
| Stsfld         | stsfld         |             |
| Stobj          | stobj          |      Y      |
| Conv_Ovf_I1_Un | conv.ovf.i1.un |      Y      |
| Conv_Ovf_I2_Un | conv.ovf.i2.un |      Y      |
| Conv_Ovf_I4_Un | conv.ovf.i4.un |      Y      |
| Conv_Ovf_I8_Un | conv.ovf.i8.un |      Y      |
| Conv_Ovf_U1_Un | conv.ovf.u1.un |      Y      |
| Conv_Ovf_U2_Un | conv.ovf.u2.un |      Y      |
| Conv_Ovf_U4_Un | conv.ovf.u4.un |      Y      |
| Conv_Ovf_U8_Un | conv.ovf.u8.un |      Y      |
| Conv_Ovf_I_Un  | conv.ovf.i.un  |      Y      |
| Conv_Ovf_U_Un  | conv.ovf.u.un  |      Y      |
| Box            | box            |      Y      |
| Newarr         | newarr         |      Y      |
| Ldlen          | ldlen          |      Y      |
| Ldelema        | ldelema        |      Y      |
| Ldelem_I1      | ldelem.i1      |      Y      |
| Ldelem_U1      | ldelem.u1      |      Y      |
| Ldelem_I2      | ldelem.i2      |      Y      |
| Ldelem_U2      | ldelem.u2      |      Y      |
| Ldelem_I4      | ldelem.i4      |      Y      |
| Ldelem_U4      | ldelem.u4      |      Y      |
| Ldelem_I8      | ldelem.i8      |      Y      |
| Ldelem_I       | ldelem.i       |             |
| Ldelem_R4      | ldelem.r4      |      Y      |
| Ldelem_R8      | ldelem.r8      |      Y      |
| Ldelem_Ref     | ldelem.ref     |      Y      |
| Stelem_I       | stelem.i       |             |
| Stelem_I1      | stelem.i1      |      Y      |
| Stelem_I2      | stelem.i2      |      Y      |
| Stelem_I4      | stelem.i4      |      Y      |
| Stelem_I8      | stelem.i8      |      Y      |
| Stelem_R4      | stelem.r4      |      Y      |
| Stelem_R8      | stelem.r8      |      Y      |
| Stelem_Ref     | stelem.ref     |      Y      |
| Ldelem         | ldelem         |      Y      |
| Stelem         | stelem         |      Y      |
| Unbox_Any      | unbox.any      |      Y      |
| Conv_Ovf_I1    | conv.ovf.i1    |      Y      |
| Conv_Ovf_U1    | conv.ovf.u1    |      Y      |
| Conv_Ovf_I2    | conv.ovf.i2    |      Y      |
| Conv_Ovf_U2    | conv.ovf.u2    |      Y      |
| Conv_Ovf_I4    | conv.ovf.i4    |      Y      |
| Conv_Ovf_U4    | conv.ovf.u4    |      Y      |
| Conv_Ovf_I8    | conv.ovf.i8    |      Y      |
| Conv_Ovf_U8    | conv.ovf.u8    |      Y      |
| Refanyval      | refanyval      |             |
| Ckfinite       | ckfinite       |             |
| Mkrefany       | mkrefany       |             |
| Ldtoken        | ldtoken        |             |
| Conv_U2        | conv.u2        |      Y      |
| Conv_U1        | conv.u1        |      Y      |
| Conv_I         | conv.i         |             |
| Conv_Ovf_I     | conv.ovf.i     |             |
| Conv_Ovf_U     | conv.ovf.u     |             |
| Add_Ovf        | add.ovf        |      Y      |
| Add_Ovf_Un     | add.ovf.un     |      Y      |
| Mul_Ovf        | mul.ovf        |      Y      |
| Mul_Ovf_Un     | mul.ovf.un     |      Y      |
| Sub_Ovf        | sub.ovf        |      Y      |
| Sub_Ovf_Un     | sub.ovf.un     |      Y      |
| Endfinally     | endfinally     | N - no need to support directly, ILGenerator weaves in as necessary |
| Leave          | leave          |      Y      |
| Leave_S        | leave.s        |      Y      |
| Stind_I        | stind.i        |             |
| Conv_U         | conv.u         |             |
| Arglist        | arglist        |      Y      |
| Ceq            | ceq            |      Y      |
| Cgt            | cgt            |      Y      |
| Cgt_Un         | cgt.un         |      Y      |
| Clt            | clt            |      Y      |
| Clt_Un         | clt.un         |      Y      |
| Ldftn          | ldftn          |             |
| Ldvirtftn      | ldvirtftn      |             |
| Ldarg          | ldarg          |      Y      |
| Ldarga         | ldarga         |      Y      |
| Starg          | starg          |      Y      |
| Ldloc          | ldloc          |      Y      |
| Ldloca         | ldloca         |      Y      |
| Stloc          | stloc          |      Y      |
| Localloc       | localloc       |             |
| Endfilter      | endfilter      | N - no need to support directly, ILGenerator weaves in as necessary |
| Unaligned      | unaligned.     |             |
| Volatile       | volatile.      |             |
| Tailcall       | tail.          |      Y      |
| Initobj        | initobj        |      Y      |
| Constrained    | constrained.   |      Y      |
| Cpblk          | cpblk          |      Y      |
| Initblk        | initblk        |      Y      |
| Rethrow        | rethrow        |      Y      |
| Sizeof         | sizeof         |             |
| Refanytype     | refanytype     |             |
| Readonly       | readonly.      |             |
