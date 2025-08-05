### Challenge Name: [Tip-Off]
---

### Description:
>We've copied the image left by the attacker, you can view it in your browser [here](https://raw.githubusercontent.com/OsintDojo/public/3f178408909bc1aae7ea2f51126984a8813b0901/sakurapwnedletter.svg).
>What username does the attacker go by?

---

### Solution:

#### 1. Understanding the Challenge:
- We have to find the username of the attacker by the image

#### 2. Step-by-Step Solution:
- I googled the username and found a github account
- There I found a PGP key
- At first it seemed gibberish, but then I base64 decoded it and this was the result
```text
darshit_2802@LAPTOP-LN6N198R:~$ base64 -d f
��`
   �
    �␦h\��^��B5|��f7�␦0�
�<8 A1X�7����+˱gp7e0Ey_&�B3���iβe��\`��=(��G�Y���K:�*a�[/1�H=�\������Л4���Qir���s�C���Y�,�|V(HS��`2���ߖR�3!#FBk��:Z��0���V��%H�;��f�������)Ѓ!��Y�'D8�Z��u3[�1�5�}4w�j9:n~tx␦r�z�vs1Ր+5�m/�rc���ah}��Pdl(���H���W��fƻҶ�ܢ[8[N���f�8�1H/�FVm��F��)2M�x\������+NG'u����.W�6E�~���;.��;␦h�V[��6��x���'s�AԐ(��� SakuraSnowAngel83@protonmail.com��
>!�Q�';���&�����ҔP`
                   �    �


�
 ��ҔP��
]���BX^����ٍr��Ԃ�,��^^z%�*�Y-��F,CԠ�BF��9Z#(�s�p�C�8���8�犇m��߱}z���PK�R�A_�.��4���9h����Q�SͭV'�[���L�;�Bѕ�Vo
                                                                                                          �Q�Wr�|�1��^��Dc\E`ӹ��^T������\��5w�␦�0ܩ��OE�T�cН�����%d�﫟<�M@�������q���J�����Jc␪*Xʕ�L��D�o��C����$,�x���a�x��.q�J��yX�"������ˬ:S�f�}��9
g����t�OP;^����cӘ*���&�,��H������������3yv����My���`
                                                    �
                                                     �&+�#D<p�4�R�}՝��x�Y�)�NV���fG�    n$���}]H�s���$v`�/,@a���B��zF�]�a���G:1��F3S!\�l���wr˃Q���&)#/�%�vY��ܥe�BNw�*�$r��m�X���HcH���Ƴ1/��ǩ-   ��w�α�{@�_���&�(;��W�Cm���o�'w�����\:��ܒDF����1>�ݰ�R�&��v�t���9��t�cu��T��L"󔿕u�-F�#U�q�,��ÿ�wmGî␦a�}������o#����ڎ)��8��~�_�[���ׄ�@�D1�v��$�[8m����ez[lk�p2۪�.�:�K=A
                                                                 �U5��)8U�z�6h��U�b�DC�f��(�σW2R���
&!�Q�';���&�����ҔP`
                   �
                        �
 ��ҔPB�
�$S��H�ʷ�!v�W�v��%L� $R�S�"-��+�S2�h)rj&�U[��F%�)j�Tף�r
���z�+8Ѡ�4-�-+������x�k�o
���6�V�{��.NzoU
               t���H?p��RΖs��Y  5�uF��f-�~n)��wv|���g�H����^��ִD�.���8/j�z�-�G�Q�oP7��>]֭��9k
�ܵ#1��+�*��y^lRW���_g��^�1�'��D�v��d߱����@�c%�Ю>m�I�ё�����jwb��i�vӠ��#���u+^��    �zQ����\���̛�Xc����)base64: invalid input
```
- Notice we got the email - SakuraSnowAngel83@protonmail.com
- Now we Have to find the real name
- I also found his twitter page where I got his reply
```
Silly me, I forgot to introduce myself! Hi there! I'm
[@AikoAbe3]!
```
- The real name is - Aiko Abe