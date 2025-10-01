# TRO CHOI KEO, BUA ,BAO
NEW CODE

from random import randint

print('CHƠI TRÒ KÉO, BÚA, BAO')
print ('HÃY CHỌN KÉO, BAO, ĐẤM:')
player = input()
computer = randint(0,2)

if computer == 0:
	computer = 'ĐẤM'
if computer == 1:
	computer = 'KÉO'
if computer == 2:
	computer = "BAO"

print('---')
print ('NGƯỜI CHƠI CHỌN:' + str(player))
print ('NGƯỜI MÁY CHỌN:' + str(computer))
print('---')

if computer == player:
	print("HÒA")
else:	
	if player == "KÉO":
		if computer == 'ĐẤM':
			print ('THUA CUỘC')
		else:
			print ("THẮNG CUỘC")
	elif player == 'ĐẤM':
		if computer == 'KÉO':
			print('THẮNG CUỘC')
		else:
			print('THUA CUỘC')
	elif player == 'BAO':
		if computer == 'KÉO':
			print('THUA CUỘC')
		else:
			print('THẮNG CUỘC')
	else: 
		print('VUI LÒNG NHẬP LẠI VÌ BẠN ĐÃ NHẬP SAI') 
		
		



