'use client';

import { useState, useEffect } from 'react';
import { useAuth } from './AuthProvider';
import { db } from '@/firebase';
import { collection, query, where, onSnapshot, doc, updateDoc, writeBatch } from 'firebase/firestore';
import { PieChart, Pie, Cell, Tooltip, ResponsiveContainer } from 'recharts';
import { Star, TrendingUp, QrCode, LogOut, Settings, MessageCircle } from 'lucide-react';
import QRCodeDisplay from './QRCodeDisplay';

export default function Dashboard() {
  const { user, storeId, logOut } = useAuth();
  const [reviews, setReviews] = useState<any[]>([]);
  const [activeTab, setActiveTab] = useState('overview');
  const [storeName, setStoreName] = useState('');
  const [isUpdatingName, setIsUpdatingName] = useState(false);
  const [isClearing, setIsClearing] = useState(false);
  const [showClearConfirm, setShowClearConfirm] = useState(false);

  useEffect(() => {
    if (!storeId) return;

    const unsubStore = onSnapshot(doc(db, 'stores', storeId), (docSnap) => {
      if (docSnap.exists()) {
        setStoreName(docSnap.data().name || '');
      }
    });

    const qReviews = query(collection(db, 'reviews'), where('storeId', '==', storeId));
    const unsubReviews = onSnapshot(qReviews, (snap) => {
      const revs = snap.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setReviews(revs.sort((a: any, b: any) => b.createdAt?.toMillis() - a.createdAt?.toMillis()));
    });

    return () => {
      unsubStore();
      unsubReviews();
    };
  }, [storeId]);

  const handleUpdateStoreName = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!storeName.trim() || !storeId) return;
    try {
      setIsUpdatingName(true);
      await updateDoc(doc(db, 'stores', storeId), {
        name: storeName.trim()
      });
      alert('Nome do restaurante atualizado com sucesso!');
    } catch (error) {
      console.error('Erro ao atualizar nome:', error);
      alert('Erro ao atualizar o nome do restaurante.');
    } finally {
      setIsUpdatingName(false);
    }
  };

  const handleClearData = () => {
    if (!storeId) return;
    if (reviews.length === 0) {
      alert('Não há avaliações para apagar.');
      return;
    }
    setShowClearConfirm(true);
  };

  const confirmClearData = async () => {
    if (!storeId) return;
    
    try {
      setIsClearing(true);
      setShowClearConfirm(false);
      
      const chunks = [];
      for (let i = 0; i < reviews.length; i += 500) {
        chunks.push(reviews.slice(i, i + 500));
      }
      
      for (const chunk of chunks) {
        const chunkBatch = writeBatch(db);
        chunk.forEach((review) => {
          chunkBatch.delete(doc(db, 'reviews', review.id));
        });
        await chunkBatch.commit();
      }
      
      alert('Todas as avaliações foram removidas com sucesso.');
    } catch (error) {
      console.error('Erro ao apagar avaliações:', error);
      alert('Erro ao apagar avaliações.');
    } finally {
      setIsClearing(false);
    }
  };

  const totalReviews = reviews.length;
  const averageRating = totalReviews > 0 
    ? (reviews.reduce((acc, curr) => acc + curr.rating, 0) / totalReviews).toFixed(1) 
    : '0.0';

  const averageEnvironment = totalReviews > 0 
    ? (reviews.reduce((acc, curr) => acc + (curr.environment || 0), 0) / totalReviews).toFixed(1) 
    : '0.0';
    
  const averageService = totalReviews > 0 
    ? (reviews.reduce((acc, curr) => acc + (curr.service || 0), 0) / totalReviews).toFixed(1) 
    : '0.0';
    
  const averageFood = totalReviews > 0 
    ? (reviews.reduce((acc, curr) => acc + (curr.food || 0), 0) / totalReviews).toFixed(1) 
    : '0.0';

  // Calculate rating distribution for PieChart
  const ratingCounts = [0, 0, 0, 0, 0];
  reviews.forEach(r => {
    if (r.rating >= 1 && r.rating <= 5) {
      ratingCounts[r.rating - 1]++;
    }
  });
  const distributionData = [
    { name: '5 Estrelas', value: ratingCounts[4] },
    { name: '4 Estrelas', value: ratingCounts[3] },
    { name: '3 Estrelas', value: ratingCounts[2] },
    { name: '2 Estrelas', value: ratingCounts[1] },
    { name: '1 Estrela', value: ratingCounts[0] },
  ].filter(d => d.value > 0);

  const COLORS = ['#22c55e', '#84cc16', '#eab308', '#f97316', '#ef4444'];

  return (
    <div className="min-h-screen bg-gray-50 flex flex-col md:flex-row">
      {/* Sidebar */}
      <aside className="w-full md:w-64 bg-white border-b md:border-b-0 md:border-r border-gray-200 flex flex-col shrink-0">
        <div className="p-4 md:p-6 border-b border-gray-200 flex justify-between items-center md:block">
          <div>
            <h1 className="text-xl md:text-2xl font-bold text-indigo-600">Fleek</h1>
            <p className="text-xs md:text-sm text-gray-500 mt-1 truncate">{user?.displayName}</p>
          </div>
          <button 
            onClick={logOut}
            className="md:hidden p-2 text-red-600 hover:bg-red-50 rounded-lg transition-colors"
          >
            <LogOut className="w-5 h-5" />
          </button>
        </div>
        <nav className="flex flex-row md:flex-col overflow-x-auto md:overflow-visible gap-2 p-3 md:p-4 md:space-y-2 [&::-webkit-scrollbar]:hidden max-w-full">
          <button 
            onClick={() => setActiveTab('overview')}
            className={`flex items-center space-x-2 md:space-x-3 px-4 py-2 md:py-3 rounded-lg transition-colors shrink-0 ${activeTab === 'overview' ? 'bg-indigo-50 text-indigo-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
            <TrendingUp className="w-4 h-4 md:w-5 md:h-5" />
            <span className="font-medium text-sm md:text-base">Visão Geral</span>
          </button>
          <button 
            onClick={() => setActiveTab('reviews')}
            className={`flex items-center space-x-2 md:space-x-3 px-4 py-2 md:py-3 rounded-lg transition-colors shrink-0 ${activeTab === 'reviews' ? 'bg-indigo-50 text-indigo-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
            <MessageCircle className="w-4 h-4 md:w-5 md:h-5" />
            <span className="font-medium text-sm md:text-base">Avaliações</span>
          </button>
          <button 
            onClick={() => setActiveTab('qrcode')}
            className={`flex items-center space-x-2 md:space-x-3 px-4 py-2 md:py-3 rounded-lg transition-colors shrink-0 ${activeTab === 'qrcode' ? 'bg-indigo-50 text-indigo-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
            <QrCode className="w-4 h-4 md:w-5 md:h-5" />
            <span className="font-medium text-sm md:text-base">QR Code</span>
          </button>
          <button 
            onClick={() => setActiveTab('settings')}
            className={`flex items-center space-x-2 md:space-x-3 px-4 py-2 md:py-3 rounded-lg transition-colors shrink-0 ${activeTab === 'settings' ? 'bg-indigo-50 text-indigo-600' : 'text-gray-600 hover:bg-gray-50'}`}
          >
            <Settings className="w-4 h-4 md:w-5 md:h-5" />
            <span className="font-medium text-sm md:text-base">Configurações</span>
          </button>
        </nav>
        <div className="hidden md:block p-4 border-t border-gray-200 mt-auto">
          <button 
            onClick={logOut}
            className="w-full flex items-center space-x-3 px-4 py-3 text-red-600 hover:bg-red-50 rounded-lg transition-colors shrink-0"
          >
            <LogOut className="w-5 h-5" />
            <span className="font-medium">Sair</span>
          </button>
        </div>
      </aside>

      {/* Main Content */}
      <main className="flex-1 p-6 md:p-8 overflow-y-auto">
        {activeTab === 'overview' && (
          <div className="space-y-6">
            <h2 className="text-2xl font-bold text-gray-900">Visão Geral</h2>
            
            {/* Stats Cards */}
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm">
                <div className="flex items-center justify-between">
                  <div>
                    <p className="text-sm font-medium text-gray-500">Avaliação Média Global</p>
                    <p className="text-3xl font-bold text-gray-900 mt-2">{averageRating}</p>
                  </div>
                  <div className="w-12 h-12 bg-yellow-100 rounded-full flex items-center justify-center">
                    <Star className="w-6 h-6 text-yellow-600" />
                  </div>
                </div>
              </div>
              <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm">
                <div className="flex items-center justify-between">
                  <div>
                    <p className="text-sm font-medium text-gray-500">Total de Avaliações</p>
                    <p className="text-3xl font-bold text-gray-900 mt-2">{totalReviews}</p>
                  </div>
                  <div className="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center">
                    <TrendingUp className="w-6 h-6 text-blue-600" />
                  </div>
                </div>
              </div>
            </div>

            {/* Detailed Metrics */}
            <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm">
              <h3 className="text-lg font-bold text-gray-900 mb-6">Métricas do Restaurante</h3>
              <div className="grid grid-cols-1 md:grid-cols-3 gap-4 md:gap-6">
                <div className="flex flex-col items-center p-6 bg-gray-50 rounded-lg border-2 border-transparent hover:border-gray-100 transition-all">
                  <span className="text-sm font-semibold uppercase tracking-wider text-gray-500 mb-2">Ambiente</span>
                  <div className="flex items-center space-x-2">
                    <span className="text-4xl font-bold text-gray-900">{averageEnvironment}</span>
                    <Star className="w-6 h-6 text-yellow-500 fill-current" />
                  </div>
                </div>
                <div className="flex flex-col items-center p-6 bg-gray-50 rounded-lg border-2 border-transparent hover:border-gray-100 transition-all">
                  <span className="text-sm font-semibold uppercase tracking-wider text-gray-500 mb-2">Atendimento</span>
                  <div className="flex items-center space-x-2">
                    <span className="text-4xl font-bold text-gray-900">{averageService}</span>
                    <Star className="w-6 h-6 text-yellow-500 fill-current" />
                  </div>
                </div>
                <div className="flex flex-col items-center p-6 bg-gray-50 rounded-lg border-2 border-transparent hover:border-gray-100 transition-all">
                  <span className="text-sm font-semibold uppercase tracking-wider text-gray-500 mb-2">Comida</span>
                  <div className="flex items-center space-x-2">
                    <span className="text-4xl font-bold text-gray-900">{averageFood}</span>
                    <Star className="w-6 h-6 text-yellow-500 fill-current" />
                  </div>
                </div>
              </div>
            </div>

            {/* Recent & Charts */}
            <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
              <div className="lg:col-span-2 bg-white p-6 rounded-xl border border-gray-200 shadow-sm flex flex-col">
                <div className="flex justify-between items-center mb-6">
                  <h3 className="text-lg font-bold text-gray-900">Últimas Avaliações</h3>
                  <button onClick={() => setActiveTab('reviews')} className="text-sm font-semibold text-indigo-600 hover:text-indigo-800">Ver todas</button>
                </div>
                <div className="space-y-4">
                  {reviews.slice(0, 4).map(review => (
                    <div key={review.id} className="p-4 border border-gray-100 rounded-xl bg-gray-50">
                      <div className="flex justify-between items-center mb-2">
                        <div className="flex space-x-1">
                          {[...Array(5)].map((_, i) => (
                            <Star key={i} className={`w-4 h-4 ${i < review.rating ? 'text-yellow-400 fill-current' : 'text-gray-300'}`} />
                          ))}
                        </div>
                        <span className="text-xs text-gray-500">
                          {review.createdAt?.toDate ? review.createdAt.toDate().toLocaleString('pt-BR', { dateStyle: 'short', timeStyle: 'short' }) : 'Recente'}
                        </span>
                      </div>
                      <div className="grid grid-cols-3 gap-2 mb-3 mt-2 text-xs text-gray-600 border-b border-gray-200 border-dashed pb-3">
                        <div>Ambiente:<br/><span className="font-medium text-gray-900">{review.environment || '-'}</span></div>
                        <div>Atendimento:<br/><span className="font-medium text-gray-900">{review.service || '-'}</span></div>
                        <div>Comida:<br/><span className="font-medium text-gray-900">{review.food || '-'}</span></div>
                      </div>
                      {review.comment && (
                        <p className="text-sm text-gray-700 italic border-l-2 border-indigo-200 pl-3">&quot;{review.comment}&quot;</p>
                      )}
                    </div>
                  ))}
                  {reviews.length === 0 && (
                    <p className="text-gray-500 text-center py-4">Nenhuma avaliação ainda.</p>
                  )}
                </div>
              </div>

              <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm flex flex-col">
                <h3 className="text-lg font-bold text-gray-900 mb-6">Distribuição de Notas</h3>
                {distributionData.length > 0 ? (
                  <div className="flex-1 flex flex-col justify-between">
                    <div className="w-full flex justify-center items-center mb-6">
                      <PieChart width={200} height={200}>
                        <Pie
                          data={distributionData}
                          cx="50%"
                          cy="50%"
                          innerRadius={60}
                          outerRadius={90}
                          paddingAngle={3}
                          dataKey="value"
                          stroke="none"
                        >
                          {distributionData.map((entry, index) => (
                            <Cell key={`cell-${index}`} fill={COLORS[index % COLORS.length]} />
                          ))}
                        </Pie>
                        <Tooltip 
                          contentStyle={{borderRadius: '12px', border: '1px solid #f3f4f6', boxShadow: '0 10px 15px -3px rgb(0 0 0 / 0.1)'}}
                          itemStyle={{fontWeight: 500}}
                        />
                      </PieChart>
                    </div>
                    <div className="space-y-2">
                      {distributionData.map((entry, index) => {
                        const percentage = ((entry.value / totalReviews) * 100).toFixed(0);
                        return (
                          <div key={entry.name} className="flex items-center justify-between p-2 rounded-lg hover:bg-gray-50 transition-colors">
                            <div className="flex items-center">
                              <span className="w-3 h-3 rounded-full mr-3" style={{ backgroundColor: COLORS[index % COLORS.length] }}></span>
                              <span className="text-sm font-medium text-gray-700">{entry.name}</span>
                            </div>
                            <div className="flex items-center gap-4">
                              <span className="text-sm font-bold text-gray-900">{entry.value}</span>
                              <span className="text-xs text-gray-500 w-8 text-right">{percentage}%</span>
                            </div>
                          </div>
                        );
                      })}
                    </div>
                  </div>
                ) : (
                  <div className="flex-1 flex flex-col items-center justify-center p-6 text-gray-400">
                    <Star className="w-12 h-12 mb-3 text-gray-200" />
                    <p className="text-center font-medium">Sem dados suficientes.</p>
                  </div>
                )}
              </div>
            </div>
          </div>
        )}

        {activeTab === 'reviews' && (
          <div className="space-y-6">
             <h2 className="text-2xl font-bold text-gray-900">Todas as Avaliações</h2>
             <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm">
                <div className="space-y-4">
                  {reviews.map(review => (
                    <div key={review.id} className="p-4 border border-gray-200 rounded-xl bg-gray-50 shadow-sm flex flex-col md:flex-row md:items-center justify-between gap-4">
                      <div className="flex-1">
                          <div className="flex items-center gap-2 mb-2">
                            <div className="flex">
                                {[...Array(5)].map((_, i) => (
                                <Star key={i} className={`w-4 h-4 ${i < review.rating ? 'text-yellow-400 fill-current' : 'text-gray-300'}`} />
                                ))}
                            </div>
                            <span className="font-bold text-gray-900 text-sm">Geral</span>
                          </div>
                          
                          {review.comment && (
                             <p className="text-sm text-gray-700 italic border-l-2 border-indigo-200 pl-3 my-3">&quot;{review.comment}&quot;</p>
                          )}
                          
                          <div className="flex gap-4 text-xs font-medium text-gray-600 bg-white border border-gray-100 p-2 rounded-lg max-w-fit">
                            <div className="flex items-center gap-1">Ambiente <Star className="w-3 h-3 text-yellow-500 fill-current"/> {review.environment}</div>
                            <div className="flex items-center gap-1">Atendimento <Star className="w-3 h-3 text-yellow-500 fill-current"/> {review.service}</div>
                            <div className="flex items-center gap-1">Comida <Star className="w-3 h-3 text-yellow-500 fill-current"/> {review.food}</div>
                          </div>
                      </div>
                      <div className="text-right text-xs text-gray-500 whitespace-nowrap">
                          {review.createdAt?.toDate ? review.createdAt.toDate().toLocaleString('pt-BR', { dateStyle: 'short', timeStyle: 'short' }) : 'Recente'}
                      </div>
                    </div>
                  ))}
                  {reviews.length === 0 && (
                    <p className="text-gray-500 text-center py-12 bg-gray-50 rounded-xl border border-gray-100">Nenhuma avaliação encontrada.</p>
                  )}
                </div>
             </div>
          </div>
        )}

        {activeTab === 'qrcode' && (
          <QRCodeDisplay storeId={storeId!} />
        )}

        {activeTab === 'settings' && (
          <div className="space-y-6 max-w-2xl">
            <h2 className="text-2xl font-bold text-gray-900">Configurações do Restaurante</h2>
            <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm">
              <form onSubmit={handleUpdateStoreName} className="space-y-4">
                <div>
                  <label htmlFor="storeName" className="block text-sm font-medium text-gray-700 mb-1">
                    Nome do Restaurante
                  </label>
                  <input
                    type="text"
                    id="storeName"
                    value={storeName}
                    onChange={(e) => setStoreName(e.target.value)}
                    className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none"
                    placeholder="Ex: Meu Restaurante"
                  />
                  <p className="mt-1 text-sm text-gray-500">
                    Este é o nome que aparecerá para os clientes no formulário de avaliação.
                  </p>
                </div>
                <button
                  type="submit"
                  disabled={isUpdatingName || !storeName.trim()}
                  className="px-6 py-2 bg-indigo-600 text-white font-medium rounded-lg hover:bg-indigo-700 disabled:opacity-50 transition-colors"
                >
                  {isUpdatingName ? 'Salvando...' : 'Salvar Alterações'}
                </button>
              </form>
            </div>

            <div className="bg-red-50 p-6 rounded-xl border border-red-100 shadow-sm">
              <h3 className="text-lg font-bold text-red-800 mb-2">Zona de Perigo</h3>
              <p className="text-sm text-red-600 mb-4">
                Apagar todas as avaliações do restaurante. Esta ação é irreversível e excluirá permanentemente todos os dados de experiência.
              </p>
              <button
                onClick={handleClearData}
                disabled={isClearing || reviews.length === 0}
                className="px-6 py-2 bg-red-600 text-white font-medium rounded-lg hover:bg-red-700 disabled:opacity-50 transition-colors"
                type="button"
              >
                {isClearing ? 'Apagando...' : 'Apagar Todas as Avaliações'}
              </button>
            </div>
          </div>
        )}
      </main>

      {showClearConfirm && (
        <div className="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/50 backdrop-blur-sm">
          <div className="bg-white rounded-xl shadow-xl max-w-md w-full p-6 text-center">
            <h3 className="text-xl font-bold text-gray-900 mb-2">Apagar avaliações?</h3>
            <p className="text-gray-600 mb-6 font-medium">Esta é uma ação permanente e você perderá todos os dados das avaliações recebidas até o momento.</p>
            <div className="flex gap-3 justify-center">
              <button
                onClick={() => setShowClearConfirm(false)}
                className="px-6 py-2.5 rounded-lg border border-gray-300 text-gray-700 font-medium hover:bg-gray-100 transition-colors"
              >
                Cancelar
              </button>
              <button
                onClick={confirmClearData}
                className="px-6 py-2.5 rounded-lg bg-red-600 text-white font-medium hover:bg-red-700 transition-colors disabled:opacity-50"
                disabled={isClearing}
              >
                {isClearing ? 'Apagando...' : 'Sim, apagar tudo'}
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
